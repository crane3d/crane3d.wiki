# 03. 核心编辑器、几何数据库、场景层级与持久化

> 核心源码：`src/editor/Editor.ts`, `src/editor/EditorSignals.ts`, `src/editor/GeometryDatabase.ts`, `src/editor/History.ts`, `src/editor/Scene.ts`, `src/editor/Images.ts`, `src/editor/Empties.ts`, `src/editor/curves/*`, `src/editor/serialization/*`

## 1. 中央协调器 (`Editor.ts` & `EditorSignals.ts`)

`Editor` 是渲染进程的依赖注入容器与生命周期枢纽，负责初始化并连接所有子系统、维护活跃视口集合、管理当前打开的 `.crane` 文档状态（`currentFilePath`、`isDirty`）以及提供文件打开/导出与新建文档入口。

| 核心属性 | 类型 | 职责说明 |
| :--- | :--- | :--- |
| **`_db` / `db`** | `GeometryDatabase` / `DatabaseLike` | 几何对象存储、SMLib `HandleRef` 与 Three.js `VisualModel` 引用计数管理、预览提交 |
| **`scene`** | `Scene` | 场景树层级（`Groups`、`Nodes`、`Empties`）、可见性、可选性与材质绑定 |
| **`selection`** | `SelectionDatabase` | 8 类拓扑选区与悬停状态管理 |
| **`signals`** | `EditorSignals` | 全局强类型事件总线 |
| **`executor`** | `CommandExecutor` | 命令入队、中断、取消与历史快照提交 |
| **`history`** / **`originator`** | `History` / `EditorOriginator` | 多子系统 Memento 备忘录收集与 Undo/Redo 栈 |
| **`importer`** | `ImporterExporter` | `.crane` / `.smb` / `.obj` / `.stl` 原生读写与 STEP/IGES 转换桥 |
| **`currentFilePath` / `isDirty`** | `string \| undefined` / `boolean` | 追踪当前 `.crane` 文档路径与未保存状态，跨打开、拖拽、导入与备份恢复持久化同步至 `document.title` 与 `TitleBar` |

### 1.1 关键事件信号 (`EditorSignals.ts`)
* **几何变更**：`objectAdded`、`objectRemoved`、`objectReplaced`、`sceneGraphChanged`
* **选区与交互**：`selectionChanged`、`selectionDelta`、`hoverDelta`、`factoryUpdated`、`commandStarted`、`commandEnded`
* **历史与文档**：`historyAdded`、`historyChanged`、`documentChanged`、`backupLoaded`、`viewportActivated`

### 1.2 进程内新建文档 (`Editor.clear()`)
`New Document` 已彻底移除早期主进程调用 `forcefullyCrashRenderer()` 强杀渲染进程的做法，改为完全在进程内执行 `Editor.clear()`：
1. 取消当前活跃命令，清空 `selection.hovered` / `selection.selected` 并立即派发 `selectionChanged` 信号，确保 `OutlinePass` 在视图销毁前释放所有 `Object3D` 引用；
2. 调用 `history.clear()` 与 `originator.clear()`（同步释放原生 SMLib 句柄、Three.js `VisualModel` / `ImageEmpty` 几何与材质、`Images` 纹理缓存）；
3. 重置 `currentFilePath` / `isDirty` 文档元数据并清除临时备份；
4. 派发 `documentChanged` / `backupLoaded` 信号刷新视口、大纲与撤销历史面板，并重新入队默认空闲命令。

## 2. 几何数据库 (`GeometryDatabase.ts` & `DatabaseProxy.ts`)

`GeometryDatabase` 维护内存中的全量 CAD 模型状态，建立 SMLib `HandleRef` 与 Three.js `VisualModel` 之间的双向映射：

| 类别 | SMLib 句柄类型 | Three.js 可视化代理 | 子拓扑元素 |
| :--- | :--- | :--- | :--- |
| **三维实体 / 片体** | `HandleRef` (`kind: 'solid'`) | `visual.Solid` | `visual.Face[]`、`visual.CurveEdge[]` |
| **空间曲线** | `HandleRef` (`kind: 'curve'`) | `visual.SpaceInstance<Curve3D>` | `visual.Curve3D`、`visual.ControlPoint[]` |
| **平面区域** | `HandleRef` (`kind: 'region'`) | `visual.PlaneInstance<Region>` | `visual.Region` |

### 2.1 核心映射、引用计数与 ID 规范
* **`handleModel: Map<SimpleName, HandleRef>`**：维护正式几何体的原生引用计数句柄（入库/临时/备忘录时 `retain()`，移除/取消/恢复/清空时 `release()`，复制时 `cloneHandle()`）。
* **`viewRefCounts: Map<visual.Item, number>`**：与原生句柄对称的 Three.js 视图对象引用计数机制（`retainView` / `releaseView`）。视图在 `insertItem`、`saveToMemento` 与 `restoreFromMemento`（先 retain 目标再 release 旧快照）期间被持有；在 `removeItem`、`replaceItem`（先派发 `objectRemoved`/`objectReplaced` 信号再 release）、`GeometryMemento.dispose()` 与 `clear()` 时递减并在归零时自动调用 `view.dispose()`，彻底消除 GPU 几何体泄漏且避免撤销栈内共享视图被提前销毁。
* **正负 ID 隔离 (`SimpleName`)**：正整数（`1, 2, ...`）分配给正式持久化对象；负整数（`-1, -2, ...`）分配给命令预览期间的临时对象。
* **`version2id` / `id2version`**：记录对象替换前后的版本映射，支撑历史回退与拓扑追溯。
* **`automatics`**：标记由闭合共面曲线自动生成的 `Region` 面域对象；`ContourManager` 通过 `transaction()` 批量聚合曲线增删改并驱动 `PlanarCurveDatabase` 与 `RegionManager` 重算 2D DCEL 区域（直接调用数据库操作，避免内核队列重入死锁）。

### 2.2 临时对象与幻影预览
* **临时对象 (`temporaryObjects`)**：命令交互拖拽期间通过 `addTemporaryItem()` / `replaceWithTemporaryItem()` 在独立 Three.js 场景中实时渲染预览体并临时隐藏原实体；临时网格生成失败时自动恢复原始对象可见性并释放临时句柄；取消时清理并恢复原状，确认时 `commit()` 正式入库。
* **幻影对象 (`phantomObjects`)**：通过 `addPhantom()` 渲染颜色编码的半透明参考体（例如布尔差集中的红色工具体预览）。
* **`clearTemporaryObjects()`**：在清空 `temporaryObjects` 与 `phantomObjects` 场景容器前，对所有可销毁子节点逐一执行 `dispose()`，防止预览体或幻影体在取消/新建文档时残留 GPU 缓冲。

## 3. 场景层级与参考图资源管理 (`Scene.ts`, `Groups.ts`, `Nodes.ts`, `Images.ts`, `Empties.ts`)

```text
Root Group (id = 0)
 ├── Group 1
 │    ├── Solids (VirtualGroup)   ──► Solid 1, Solid 2
 │    ├── Curves (VirtualGroup)   ──► Curve 1
 │    └── Empties (VirtualGroup)  ──► Reference Image 1
 └── Group 2
      └── Sub-Group ...
```

* **真实节点 (`RealNodeItem`)** 包括容器节点 `Group` 与叶子节点 `LeafNodeItem`（`Solid`、`SpaceInstance`、`Empty`）；每个 `Group` 内部自动按类型划分为 `Solids` / `Curves` / `Empties` 三个 **`VirtualGroup`** 便于大纲折叠。
* **可见性与可选性传播**：`Nodes` 维护 `hidden`（用户隐藏）、`invisible`（系统临时隐藏）与 `unselectable`（锁定不可选）集合；父级 `Group` 的隐藏/锁定状态向所有子孙节点自动继承，单节点在可见父组内可独立切换。
* **当前工作组 (`scene.cwd`)**：新建或镜像生成的几何体自动归入当前活跃工作组。
* **参考图纹理与 `ImageEmpty` 生命周期分离 (`Images.ts` & `Empties.ts`)**：
  * `Images` 集中持有所有加载的 `THREE.Texture` 缓存并在 `Images.clear()` 时统一释放纹理资源；
  * `ImageEmpty.dispose()` 仅销毁自身独享的 `plane.geometry` 与 `plane.material`，**不再**销毁共享的 `material.map`，避免复制参考图后删除其中一个实例导致其余实例黑屏；
  * `Empties` 维护 `emptyRefCounts` 引用计数（`retainEmpty` / `releaseEmpty`），并在 `add`、`delete`、`removeItem`、`saveToMemento`、`restoreFromMemento`、`EmptyMemento.dispose()` 与 `clear()` 中成对管理 `ImageEmpty` 的销毁时机。

## 4. Memento 历史撤销系统 (`History.ts`)

```mermaid
classDiagram
    class History {
        -_undoStack: HistoryStackItem[]
        -_redoStack: HistoryStackItem[]
        +add(name, before)
        +undo()
        +redo()
        +clear()
    }
    class EditorOriginator {
        +saveToMemento(): Memento
        +restoreFromMemento(m: Memento)
        +validate()
        +clear()
    }
    class Memento {
        +db: GeometryMemento
        +empties: EmptyMemento
        +scene: SceneMemento
        +materials: MaterialMemento
        +selection: SelectionMemento
        +snaps: SnapMemento
        +crosses: CrossPointMemento
        +curves: CurveMemento
        +dispose()
    }
    History o-- EditorOriginator
    EditorOriginator --> Memento
```

* 每次修改命令执行前，由 `originator.saveToMemento()` 抓取 `before` 快照；命令提交后 `history.add()` 抓取 `after` 快照压入 `_undoStack`，同时调用 `dispose()` 释放被丢弃的 `_redoStack` 备忘录资源（包括 `db` 与 `empties`）。
* **共享 Memento 保护**：相邻历史项共享同一个 `Memento` 引用（`item[i].after === item[i+1].before`），`History.add()` 在丢弃 `_redoStack` 时会跳过仍被 `_undoStack` 引用的 `Memento`，防止误释放当前活跃历史快照。
* **瞬态快照 `try ... finally` 释放**：序列化与句柄收集路径（`GeometryDatabase.serialize()`、`ImporterExporter.collectActiveSolidHandles()`、`Crane3DDocument.serialize()`）中临时创建的 `saveToMemento()` 快照均通过 `try ... finally { memento.dispose(); }` 确保即时释放。
* `Editor` 监听 `historyAdded` 信号自动将当前文档标记为未保存（`isDirty = true`），并触发 `documentChanged` 更新顶栏提示点。

## 5. 文档序列化与外部格式互操作 (`src/editor/serialization/`)

* **`.crane` 项目文件格式 (`Crane3DDocument.ts` & `Chunkifier.ts`)**：
  * 采用 7 字节 `'crane3d'` 魔数头与 **v2 分块容器（`CRDB`）**，`schemaVersion: 2, kernel: 'smlib'`。
  * 几何块存储 SMLib `CSMB` v1 二进制流（内嵌 `CraneTopologyIdAttr` 拓扑 ID 表）；元数据块以 JSON 存储场景树、分组、名称、材质、图层与辅助空物体。
  * 读取旧版 v1 非 SMLib 文档时显式抛出 `LegacyDocumentVersionError`。
* **外部格式 (`ImporterExporter.ts`)**：原生支持 `.smb` / `.obj` / `.stl` 导入导出，并通过 `crane-cad-converter` 子进程 CLI 支持 `.step` / `.stp` / `.iges` / `.igs`。
* **崩溃安全自动恢复 (`Backup.ts` & `TempDir.ts`)**：
  * 定期在系统临时目录写入 `backup.<env>.crane`，异常退出重启后自动恢复现场。
  * **`Backup.load()` `.loading.lock` 崩溃循环防护**：加载备份前先写入 `.loading.lock` 哨兵文件并在成功完成后删除；若加载期间触发原生崩溃，下次启动检测到残留锁文件时自动将损坏备份隔离重命名为 `backup.corrupt.<timestamp>.crane` 并干净启动，同时支持通过环境变量 `CRANE3D_SKIP_BACKUP=1` 或菜单 `Help -> Emergency clear backup` 手动跳过恢复。
