# Crane3D 全代码库数据类型调研（模块、生命周期与相互转换）

> 本文档系统梳理 Crane3D（`src/`）中涵盖**数学原语、内核几何、离散网格、显示视图、逻辑场景、材质贴图、交互选择与捕捉、历史快照及持久化文件**的全部核心数据类型。每种数据严格按照 **所在模块 → 生命周期 → 相互转换** 三个维度进行说明。

---

## 0. 全局数据流与转换全景

```mermaid
flowchart LR
    Disk["持久化文件<br/>.crane (JSON+CRDB .smb)<br/>.stp / .igs / .sat / .x_t / .obj"]
    Kernel["内核几何层 (src/kernel)<br/>RawHandle / HandleRef<br/>(solid / sheet / curve / region)"]
    Mesh["离散中间层 (src/kernel & MeshCreator)<br/>KernelMeshData<br/>(FaceMeshChunk / EdgePolylineChunk)"]
    Visual["显示视图层 (src/visual_model)<br/>Solid / SpaceInstance / PlaneInstance<br/>FaceGroup / CurveGroup / TemporaryObject"]
    Scene["逻辑场景与资产层 (src/editor)<br/>GeometryDatabase / Scene / Nodes / Groups<br/>MaterialDatabase / Images / Empties"]
    Interact["交互状态层 (src/selection & snaps & command)<br/>Selection / Selectable / Snap / Gizmo"]
    History["历史快照层 (src/editor/History.ts)<br/>Memento (11个子快照)"]

    Disk <-->|"serializeToSmb / deserializeFromSmb<br/>ImporterExporter / Crane3DDocument"| Kernel
    Kernel -->|"tessellate / sampleCurve<br/>CachedSerialMeshCreator"| Mesh
    Mesh -->|"VisualModelBuilder<br/>fromKernelMesh / fromKernelCurve"| Visual
    Visual <-->|"geometryModel / topologyModel<br/>NodeKey / NodeTransform"| Scene
    Visual <-->|"GeometryPicker / Boxcaster<br/>SnapPicker / RenderedSceneBuilder"| Interact
    Scene <-->|"saveToMemento / restoreFromMemento"| History
    History <-->|"Crane3DDocument.serialize / load"| Disk
    Visual -->|"ExportFactory + OBJExporter"| Disk
```

---

## 1. 基础数学与坐标原语

### 1.1 内核轻量数学原语（`Vec2`、`Vec3`、`Mat4`、`BoundingBox3`、`Vec3Like`、`QuatLike`）

- **所在模块**：`src/kernel/types.ts`、`src/kernel/math.ts`、`src/util/Conversion.ts`
- **生命周期**：
  - **创建**：在调用 SMLib C++ 绑定层、内核查询（`KernelFaceInfo`、`KernelEdgeInfo`、`KernelMassProperties`）或命令参数传递时按值创建（纯 JS 数组或只读对象字面量，无原生内存句柄）。
  - **使用**：作为跨 JS/C++ N-API 边界的无依赖数据结构（`Mat4` 采用与 `THREE.Matrix4.elements` 一致的 16 元列主序数组）。
  - **销毁**：纯 JS 短生命周期值对象，随作用域结束由 V8 GC 自动回收。
- **相互转换**：
  - `Vec3Like`（含 `THREE.Vector3`） ↔ `Vec3`（`readonly [number, number, number]`）：通过 `src/kernel/types.ts` 中的 `toVec3(v)` 与 `fromVec3(v)` 互转。
  - `THREE.Matrix4` ↔ `Mat4`：通过 `matrix.elements`（列主序 16 元数组）直接互通。
  - `THREE.Quaternion` ↔ `{ axis, angle }`：通过 `src/util/Conversion.ts` 的 `quat2axisAngle(quat)` 转换。
  - 单位换算：SMLib 新路径直接采用 **1:1 世界单位**；遗留兼容路径通过 `Conversion.ts` 的 `unit(x)`（`×100`）与 `deunit(x)`（`/100`）换算，角度通过 `deg2rad()` / `rad2deg()` 互转。

### 1.2 Three.js 数学对象（`THREE.Vector3`、`THREE.Quaternion`、`THREE.Matrix4`、`THREE.Box3`、`THREE.Plane`、`THREE.Ray`）

- **所在模块**：`src/util/Constants.ts`、`src/components/viewport/`、`src/editor/snaps/`、`src/editor/Nodes.ts`、`src/command/`
- **生命周期**：
  - **创建**：在视口相机、节点变换（`NodeTransform`）、面包围盒（`Face.boundingBox`）、捕捉几何体与 Gizmo 拖拽状态中创建或作为对象成员变量长期复用。
  - **使用**：参与 Three.js 场景变换、射线拾取、捕捉投影与相机矩阵计算。
  - **销毁**：纯 JS 堆对象，随宿主对象释放由 V8 GC 回收；序列化时转为 `number[]`（`toArray()` / `fromArray()`）。
- **相互转换**：
  - `BoundingBox3`（6 元数组） → `THREE.Box3`：在 `FaceGroupBuilder.fromKernelChunks()` 中将 `[minX..maxZ]` 构造为 `new THREE.Box3(min, max)` 挂载至 `Face`。
  - `THREE.Vector3` / `THREE.Quaternion` ↔ JSON 数组：在 `Crane3DDocument.ts` 中通过 `.toArray()` 与 `.fromArray()` 序列化/反序列化。

---

## 2. 内核几何与拓扑数据（SMLib Kernel）

### 2.1 `RawHandle` 与 `HandleRef`（引用计数内核句柄）

- **所在模块**：`src/kernel/types.ts`（`RawHandle`、`KernelEntityKind`）、`src/kernel/smlib/handle-ref.ts`（`HandleRef`）、`src/kernel/smlib/*.ts`
- **数据结构**：
  - `RawHandle = { id: number, generation: number, kind: 'solid' | 'sheet' | 'curve' | 'region' }`（对应 C++ HandleTable 槽位与代数防悬空标识）。
  - `HandleRef` 封装 `raw: RawHandle`、引用计数 `refCount` 与 `FinalizationRegistry` 兜底回收器。
- **生命周期**：
  1. **创建**：由 `getKernel().primitives` / `solids` / `curves` / `io.deserializeFromSmb` / `lifecycle.cloneHandle` 分配 C++ B-Rep/曲线对象并返回 `RawHandle`，随即由调用方包装为 `HandleRef`（初始 `refCount = 1`）。
  2. **活跃与共享**：
     - 插入 `GeometryDatabase.insertItem()` 时 `model.retain()` 并存入 `handleModel`；
     - 创建临时预览 `_addTemporaryItem()` 时 `model.retain()`；
     - 保存历史快照 `GeometryDatabase.saveToMemento()` 时对所有句柄 `retain()`；
     - `restoreFromMemento()` 时先对目标快照 `retain()`，再对旧 `handleModel` `release()`，确保共享句柄不会在中途归零。
  3. **销毁**：当 `_removeItem()`、`TemporaryObject.cancel()`、`GeometryFactory` 的 `finally` 块、`GeometryMemento.dispose()`、`GeometryDatabase.clear()` 调用 `release()` 使 `refCount <= 0` 时，立即触发 `kernel.lifecycle.disposeHandle(raw)` 释放 C++ 原生内存，并从 `FinalizationRegistry` 注销。
- **相互转换**：
  - `HandleRef` → `KernelMeshData` / `Float32Array`：经 `CachedSerialMeshCreator.createKernelMesh(raw, quality)` 或 `kernel.curves.sampleCurve()` 转为离散网格/采样点。
  - `HandleRef`（`solid` 的某条边） → `HandleRef`（`curve`）：经 `kernel.curves.extractEdgeCurve({ handle, edgeId })` 提取独立空间曲线（见 `GeometryDatabase.duplicate(edge)`）。
  - `HandleRef` ↔ `Uint8Array` / `Buffer`（`.smb`）：经 `kernel.io.serializeToSmb(raw)` / `deserializeFromSmb(buf)` 双向转换。
  - `HandleRef` ↔ 外部 CAD 格式（`.stp`/`.igs`/`.sat`/`.x_t`）：经 `kernel.io` 导入/导出接口转换。

### 2.2 内核查询与变更结果（`KernelFaceInfo`、`KernelEdgeInfo`、`KernelMassProperties`、`TopologyChangeRecord`、`CurveCanonicalInfo`、`CurveControlPointsResult`、`KernelResult<T>`）

- **所在模块**：`src/kernel/types.ts`、`src/kernel/smlib/queries.ts`、`src/kernel/smlib/solids.ts`、`src/kernel/smlib/curves.ts`
- **生命周期**：
  - **创建**：在命令执行（如选面建施工平面、倒角、捕捉提取圆心/中点、属性查询）时按需同步调用 C++ 查询接口生成，以 `KernelResult<T>`（`{ ok: true, value } | { ok: false, error: KernelError }`）包裹返回。
  - **销毁**：瞬时只读值对象，消费后立即由 V8 GC 回收。
- **相互转换**：
  - `HandleRef` + `faceId` / `edgeId` → `KernelFaceInfo` / `KernelEdgeInfo` → `ConstructionPlaneSnap` / `PointSnap` / `AxisSnap`（用于构造施工平面与捕捉点）。
  - `SolidOperationOutput`（`{ handle, changes?: TopologyChangeRecord }`） → 新 `HandleRef` 及旧拓扑 ID 到新拓扑 ID 的映射。

---

## 3. 离散网格与采样中间数据（Tessellation Bridge）

### 3.1 `KernelMeshData`、`FaceMeshChunk`、`EdgePolylineChunk`、`VertexPoint`

- **所在模块**：`src/kernel/types.ts`、`src/kernel/smlib/tessellation.ts`、`src/editor/MeshCreator.ts`（`CachedSerialMeshCreator`）
- **数据结构**：
  - `FaceMeshChunk`：`{ faceId, positions: Float32Array, normals: Float32Array, indices: Uint32Array, boundingBox: BoundingBox3 }`。
  - `EdgePolylineChunk`：`{ edgeId, positions: Float32Array, startVertexId, endVertexId }`。
  - `VertexPoint`：`{ vertexId, position: Vec3 }`。
- **生命周期**：
  1. **创建**：由 `CachedSerialMeshCreator.createKernelMesh(raw, quality)` 调用 `kernel.tessellation.tessellate(raw, options)` 生成（按 `'preview'` / `'standard'` / `'fine'` 三档精度）。
  2. **缓存**：按句柄标识与精度缓存在 `CachedSerialMeshCreator` 的 LRU 缓存（默认容量 256）中，重复构建同句柄视图时直接命中缓存。
  3. **销毁**：LRU 淘汰或 `GeometryDatabase.clear()` 调用 `kernelMeshCreator.clear()` 后，由 V8 GC 回收其托管的 `Float32Array` / `Uint32Array`。
- **相互转换**：
  - `RawHandle` → `KernelMeshData`：由 `kernel.tessellation.tessellate()` 离散化生成。
  - `KernelMeshData` → `visual.Solid` / `visual.PlaneInstance<Region>`：由 `SolidBuilder.fromKernelMesh()` / `PlaneInstanceBuilder.fromKernelMesh()` 合并为单份 Three.js `BufferGeometry` 与 `LineSegmentsGeometry`。
  - `KernelMeshData` → `THREE.WireframeGeometry` / `THREE.Mesh`：由 `ExportFactory.calc()` 直接用于 OBJ 导出预览与合并。

---

## 4. 显示与可视化数据（VisualModel / Three.js）

### 4.1 正式视图场景树（`visual.Item`、`Solid`、`SpaceInstance<Curve3D | Surface>`、`PlaneInstance<Region>`）及其拓扑子节点（`FaceGroup` / `Face`、`CurveGroup` / `CurveEdge` / `CurveSegment`、`ControlPointGroup` / `ControlPoint`）

- **所在模块**：`src/visual_model/VisualModel.ts`、`src/visual_model/VisualModelBuilder.ts`、`src/visual_model/VisualModelRaycasting.ts`、`src/visual_model/VisualModelBoxcasting.ts`、`src/visual_model/RenderedSceneBuilder.ts`
- **对象层级**：
  - `Solid` → `SolidLOD (THREE.LOD)` → `SolidLevel (THREE.Group)` → `FaceGroup (单 THREE.Mesh + Face[])` & `CurveGroup<CurveEdge> (实线/X-Ray 两个 LineSegments2 + temp 组 + CurveEdge[])`；另含懒加载克隆网格 `Solid._outline`。
  - `SpaceInstance<Curve3D>` → `Curve3D` → `CurveGroup<CurveSegment>` & `ControlPointGroup (BetterRaycastingPoints)`。
  - `PlaneInstance<Region>` → `Region` → `THREE.Mesh`。
  - 所有节点配合 `Layers`（`Solid`、`Face`、`CurveEdge`、`CurveEdge_XRay`、`Curve`、`ControlPoint`、`Region`、`Empty`、`Overlay`、`ObjectGizmo` 等）与 `RenderOrder` 控制渲染可见性与层级。
- **生命周期**：
  1. **创建**：由 `GeometryDatabase.insertItem()` 调用 `VisualModelBuilder` 构造，分配正数 `simpleName`（存入 `userData.simpleName`），存入 `geometryModel` 并在 `topologyModel` / `controlPointModel` 注册面、边与控制点视图。
  2. **渲染与高亮**：每帧由 `Viewport.render()` 动态 `scene.add()` 挂入主场景，帧末 `scene.clear()` 解挂；`RenderedSceneBuilder` 通过修改 `FaceGroup.mesh.geometry.groups` 的 `materialIndex`、动态切片 `CurveGroup.slice()` 到 `edgegroup.temp`、改写 `ControlPointGroup` 顶点色缓冲实现高亮。
  3. **销毁**：用户删除后暂留于 `History` 的 `GeometryMemento` 中支持 Undo/Redo；当前仅临时对象调用了 `view.dispose()`，正式对象随撤销栈淘汰或清空时的 GPU 释放缺口已在 [docs/todo/threeissues.md](todo-threeissues) 规划修复。
- **相互转换**：
  - `KernelMeshData` / 采样 `Float32Array` → `visual.Item`：经 `SolidBuilder` / `SpaceInstanceBuilder` / `PlaneInstanceBuilder` 构建。
  - `visual.Item` → `HandleRef` / `gk.Item`：经 `GeometryDatabase.lookupHandle(view)` / `lookup(view)` 反查内核句柄。
  - `visual.Face` / `visual.CurveEdge` → 所属 `visual.Solid` 与内核 `faceId`/`edgeId`：通过 `parentItem` 与 `faceId`/`edgeId` 属性双向定位。
  - `visual.Solid` → `outline: THREE.Object3D`：经 `Solid.computeOutline()` 克隆面网格送入 `OutlinePass`。
  - `visual.CurveEdge[]` → `LineSegments2` / `THREE.Line`：经 `CurveGroup.slice(edges, kind)` 从 `instanceStart` 缓冲区切片生成高亮或辅助线。

### 4.2 交互过程中的临时几何数据（`GeometryFactory` / `AbstractFactory` / `TemporaryObject` / `PhantomInfo`）

- **所在模块**：`src/command/AbstractFactory.ts`、`src/command/GeometryFactory.ts`、`src/command/MultiFactory.ts`、`src/editor/DatabaseLike.ts`、`src/editor/GeometryDatabase.ts`（特例实现：`src/commands/export/ExportFactory.ts`、`src/commands/translate/`）
- **核心数据构成**：
  - **`temps: TemporaryObject[]`（主预览临时体）**：由 `calculate()` 生成临时内核 `HandleRef`，经 `db.addTemporaryItem()` 或 `db.replaceWithTemporaryItem(from, to)` 按 `'preview'` 精度（曲线 `chordTolerance: 0.05`）构建 `visual.Item`，分配**负数 ID**（`negativeCounter--`），挂载至独立场景 `db.temporaryObjects`。
  - **`phants: TemporaryObject[]`（幻影可视化体）**：由 `calculatePhantoms(): Promise<PhantomInfo[]>` 生成（如 `BooleanFactory`、`CutFactory`、`FilletFactory`、`PipeFactory`、`MirrorFactory`、`LineFactory`、`RebuildFactory`），携带 `MaterialOverride`（如半透明红色差集工具体），经 `db.addPhantom()` 挂载至独立场景 `db.phantomObjects`。
  - **`hidden: THREE.Object3D[]` 与 `originalItems`**：记录预览期间被临时隐藏的原正式物体（如布尔合并消费多个实体时多余的原物体），以便出错、下一次更新或取消时恢复显示。
  - **数据隔离特性**：临时对象**不进入** `geometryModel`、`topologyModel`、`controlPointModel`、`Scene`、`Outliner` 与 `History` 撤销栈，避免高频拖拽污染业务数据与历史记录。
- **完整生命周期与异步状态机**：
  1. **状态机流转（`GeometryFactory`）**：维护 `none | updating (step, hasNext, failed) | updated | failed | cancelled | committed`。交互拖拽高频触发 `update()` 时，若前一次计算仍处于 `updating`，不会并发堆积任务，而是置 `hasNext = true` 丢弃中间过时请求；当前批次完成后由 `continueUpdatingIfMoreWork()` 自动用最新参数补跑一次。
  2. **并行计算与防闪烁双缓冲切换**：
     - `update()` 同时启动 `doPhantoms(abortEarly)` 与 `doUpdate(abortEarly)`；
     - `doUpdate()` 先异步计算 `calculate()` 与全部临时网格（新建 `TemporaryObject` 初始 `visible = false`）；
     - 全部就绪后**同步执行切换**：`restoreOriginalItems()` → 隐藏本轮被消费的 `toHide` → `cleanupTemps()` 销毁上一轮临时体 → `showTemps(finished)` 显示新临时体（并隐藏替换型 `ancestor`）→ 派发 `signals.factoryUpdated` 触发渲染。
  3. **竞态与异常回收**：任意 `await` 之后检查 `abortEarly()`（命令已 `cancelled` 或 `committed`），若命中则立即对临时 `HandleRef` 执行 `release()`、对已建成的临时体执行 `cancel()`；`calculate()` 抛出 `ValidationError` / 内核错误时隐藏临时体、恢复原物体并派发 `factoryUpdateFailed`。
  4. **销毁与提交**：
     - 每次 `TemporaryObject.cancel()` 幂等执行：`view.dispose()`（立即释放 GPU 缓冲）→ `into.remove(view)` → `retainedHandle.release()`（释放临时内核句柄）→ 恢复 `ancestor.visible = true`；
     - 取消或提交后的 `finalize()` 统一调用 `cleanupTemps()`、`cleanupPhantoms()`、`restoreOriginalItems()` 与 `dispose()`。
- **两种特殊临时预览路径**：
  - **矩阵快速优化路径（`isTemporaryOptimization`）**：部分变换工厂在预览期间不调用内核重算，而是直接修改原 `visual.Item` 的 `position`/`quaternion`/`scale`（此时 `VisualModel.ts` 的 `isTemporaryOptimization` 返回 `true`，`SnapPickerStrategy.ts` 据此跳过该物体避免自捕捉）；取消或提交前由 `AbstractFactory.ensureTemporaryModificationsToOriginalItemsAreRolledBack()` 统一将矩阵重置为单位矩阵并恢复 `visible = true`。
  - **自定义几何临时路径（`ExportFactory`）**：绕过 `db.addTemporaryItem()`，直接由 SMLib `'fine'` 细分结果构造 `WireframeGeometry` + `LineSegments` 封装为 `TemporaryObject` 挂入 `db.temporaryObjects`，并在 `cancel()` 中显式释放 `line.geometry` 与 `line.userData.geometry`。
- **相互转换**：
  - 命令参数 → `calculate()` → 临时 `HandleRef` → `'preview'` 细分/采样 → `TemporaryObject`（临时 `visual.Item`，挂入 `temporaryObjects` / `phantomObjects`）；
  - 确认提交时：`doCommit()` 重新调用 `calculate()` → 通过 `db.addItem()` / `replaceItem()` / `removeItem()` 按 `'standard'` 精度转为正式 `visual.Item` 并纳入 `Scene` 与 `History`。

---

## 5. 编辑器核心数据库与逻辑场景数据

### 5.1 `GeometryDatabase` 核心映射表

- **所在模块**：`src/editor/GeometryDatabase.ts`、`src/editor/DatabaseLike.ts`
- **核心数据结构**：
  - `geometryModel: Map<SimpleName, { view: visual.Item, model: gk.Item }>`
  - `handleModel: Map<SimpleName, HandleRef>`
  - `topologyModel: Map<string, TopologyData>`（键格式 `face,<parentId>,<faceId>` / `edge,<parentId>,<edgeId>`）
  - `controlPointModel: Map<string, ControlPointData>`（键格式 `control-point,<parentId>,<index>`）
  - `version2id` / `id2version`（支持 `replaceItem` 保持稳定逻辑 ID 与递增版本 ID 映射）
  - `automatics: Set<SimpleName>`（系统自动生成的辅助对象，如自动识别的闭合区域 `Region`）
- **生命周期**：随 `Editor` 实例化创建；经 `addItem` / `replaceItem` / `removeItem` 演进；通过 `saveToMemento()` / `restoreFromMemento()` 参与撤销重做；在新建/打开文档时经 `clear()` 重置。
- **相互转换**：
  - `SimpleName` ↔ `visual.Item` / `HandleRef`：经 `lookupItemById()`、`lookupHandleById()`、`lookupById()` 互查。
  - `GeometryDatabase` ↔ `GeometryMemento`：经 `saveToMemento()` / `restoreFromMemento()` 浅拷贝各 `Map`/`Set`（并对 `HandleRef` 增减引用计数）。

### 5.2 逻辑场景树、节点与分组（`Scene`、`Nodes`、`Groups`）

- **所在模块**：`src/editor/Scene.ts`、`src/editor/Nodes.ts`、`src/editor/Groups.ts`、`src/editor/TypeManager.ts`
- **核心数据结构**：
  - `NodeDekey`：`{ tag: 'Item' | 'Group' | 'Empty', id } | { tag: 'VirtualGroup', id, type }`；编码为字符串 `NodeKey`（如 `"Item,1"`、`"Group,0"`、`"Empty,0"`）。
  - `NodeItem` / `RealNodeItem` / `LeafNodeItem`：统一抽象 `visual.Item`、`Group`、`VirtualGroup`、`Empty`。
  - `Nodes` 元数据表：`id2material`、`hidden`、`invisible`、`unselectable`、`node2name`、`node2transform: Map<NodeKey, NodeTransform>`（`{ position, quaternion, scale }`）。
  - `Groups` 树结构：`member2parent: Map<NodeKey, GroupId>`、`group2children: Map<GroupId, Set<NodeKey>>`。
- **生命周期**：
  1. **创建**：监听 `signals.objectAdded`（`agent === 'user'`）与 `signals.emptyAdded` 自动纳入当前工作组 `scene.cwd`；`createGroup()` 创建新分组。
  2. **活跃使用**：每次渲染前由 `scene.visibleObjects` 递归计算可见对象列表；拾取前由 `scene.selectableObjects` 过滤可选对象；`Outliner` UI 直接绑定该树结构。
  3. **销毁**：监听 `objectRemoved` / `emptyRemoved` / `groupDeleted` 清理 `Nodes` 元数据与 `Groups` 成员关系；支持经 `SceneMemento`（`NodeMemento` + `GroupMemento`）撤销恢复；文档重置时 `clear()`。
- **相互转换**：
  - `NodeItem` ↔ `NodeKey` ↔ `NodeDekey`：经 `Nodes.key()`、`Nodes.dekey()`、`item2key()` 互转。
  - `Scene` 逻辑树 → `visual.SpaceItem[]`：经 `scene.visibleObjects` / `scene.selectableObjects` 扁平化为 Three.js 渲染与拾取列表。
  - `Scene` ↔ `SceneMemento` ↔ `Crane3DJSON.nodes / groups`：经 `History` 与 `Crane3DDocument` 转换。

### 5.3 平面草图、交点与区域衍生数据（`PlanarCurveDatabase`、`CrossPointDatabase`、`RegionManager`、`ContourManager`）

- **所在模块**：`src/editor/curves/PlanarCurveDatabase.ts`、`CrossPointDatabase.ts`、`RegionManager.ts`、`ContourManager.ts`、`src/kernel/geometry2d/PlanarRegionExtractor.ts`
- **核心数据结构**：
  - `PlanarCurveDatabase`：`curve2info: Map<SimpleName, CurveInfo>`、`kernelCurveHandles: Map<SimpleName, HandleRef>`、`placements: Set<Placement3D>`。
  - `CrossPointDatabase`：`CrossPoint`、`CrossableCurve`、`id2cross`、`curve2touched`（记录曲线间交点关系）。
  - `RegionManager` / `ContourManager`：作为 `DatabaseLike` 的门面层（`Editor.db = this.contours`），拦截曲线增删改事务（`Transaction { dirty, deleted, added }`），自动提取共面闭合草图区域。
- **生命周期**：随空间曲线的添加、修改、删除在事务 `commit()` 中动态重算；自动生成的 `PlaneInstance<Region>` 以 `agent = 'automatic'` 写入 `GeometryDatabase`；通过 `CurveMemento` / `CrossPointMemento` 参与撤销恢复，文档切换时 `clear()`。
- **相互转换**：
  - `visual.SpaceInstance<Curve3D>`（曲线集合） → `PlanarRegionExtractor` → 自动生成 `HandleRef(kind='region')` → `visual.PlaneInstance<Region>`（可供 `Extrude` 等命令直接拉伸为 `Solid`）。

---

## 6. 材质、纹理与参考图数据

### 6.1 材质数据（`MaterialDatabase`、`RenderedSceneBuilder` 材质、`GizmoMaterialDatabase`）

- **所在模块**：`src/editor/MaterialDatabase.ts`、`src/visual_model/RenderedSceneBuilder.ts`、`src/visual_model/PreviewMaterials.ts`、`src/command/GizmoMaterials.ts`
- **生命周期**：
  - **共享基础材质**：模块加载时静态创建（`line`、`line_dashed`、`previewLine`、`face_unhighlighted_matcap`、`region_unhighlighted`、`controlPoint` 等），常驻整个应用生命周期；每帧渲染前响应 `renderPrepared` 同步 `LineMaterial.resolution`。
  - **用户自定义材质**：由 `SetMaterialCommand` 克隆 `defaultPhysicalMaterial` / `defaultImageEmptyMaterial` 后通过 `materials.add()` 存入 `BasicMaterialDatabase.materials`（`Map<number, { name, material }>`），随 `MaterialMemento` 参与撤销，文档清空时 `clear()`。
  - **Gizmo 材质**：由 `GizmoMaterialDatabase` 集中创建与管理，提供 `dispose()` 方法统一释放。
- **相互转换**：
  - `materialId: number` ↔ `THREE.Material`：通过 `Nodes.id2material` + `MaterialDatabase.get(id)` 关联到 `Solid` / `Group` / `ImageEmpty`。
  - `THREE.MeshPhysicalMaterial` / `THREE.MeshBasicMaterial` ↔ `Crane3DJSON.materials`（glTF 风格 PBR 字段）：在 `Crane3DDocument.ts` 中双向序列化。

### 6.2 纹理与参考图数据（`TextureLoader`、`Images`、`Empties` / `ImageEmpty`）

- **所在模块**：`src/editor/TextureLoader.ts`、`src/editor/Images.ts`、`src/editor/Empties.ts`
- **生命周期**：
  - **EXR 贴图（`TextureLoader`）**：首次调用 `textures.get(filename)` 时经 `EXRLoader` 异步加载 `THREE.DataTexture`（Matcap / HDRI）并永久缓存在 `map` 中。
  - **参考图纹理（`Images`）**：导入图片或打开 `.crane` 文档时，`images.add(filePath, Buffer)` 创建临时 `Blob` ObjectURL 经 `THREE.TextureLoader` 解码为 `SRGBColorSpace` `THREE.Texture`，加载完成后立即 `URL.revokeObjectURL()`，纹理缓存于 `path2texture`；文档清空时调用 `images.clear()`。
  - **参考图平面（`ImageEmpty`）**：由 `Empties.addImage(filePath)` 创建（含 `PlaneGeometry` + `MeshBasicMaterial`），分配 `EmptyId` 并挂入 `Scene`；支持 `duplicate()` 复用同一份 `THREE.Texture`；删除时经 `Empties.delete()` 移出活跃表（保留在 `EmptyMemento` 供撤销），仅 `removeItem()` 调用 `empty.dispose()`（存在共享纹理与几何体释放缺口，详见 `threeissues.md`）。
- **相互转换**：
  - 本地图片文件 `Buffer` → `Blob` → `THREE.Texture`（`Images`）→ `ImageEmpty`（`THREE.Mesh` 平面）→ `EmptyJSON`（仅序列化 `{ type: 'Image', image: uri }` 及 `NodeTransform`）。

---

## 7. 交互、选择、捕捉与视口数据

### 7.1 选择与悬停数据（`Selectable`、`Selection`、`SelectionDatabase`、`SelectionModeSet`）

- **所在模块**：`src/selection/SelectionDatabase.ts`、`TypedSelection.ts`、`SelectionModeSet.ts`、`ViewportSelector.ts`、`Boxcaster.ts`
- **数据结构**：
  - `Selectable`：`Solid | SpaceInstance<Curve3D> | PlaneInstance<Region> | Face | CurveEdge | ControlPoint | Group | Empty`。
  - `Selection` 内部以 ID 集合存储（`solidIds`、`edgeIds`、`faceIds`、`regionIds`、`curveIds`、`controlPointIds`、`groupIds`、`emptyIds`）并维护 `parentsWithSelectedChildren: RefCounter<SimpleName>`（防止同时选中实体及其子面/子边）。
  - `SelectionDatabase` 同时维护 `selected`（持久化选择）与 `hovered`（瞬时悬停）。
- **生命周期**：随 `Editor` 创建；监听 `objectRemoved` / `objectReplaced` / `objectHidden` / `objectUnselectable` 自动剔除失效 ID；`selected` 通过 `SelectionMemento` 纳入撤销栈，`hovered` 在鼠标移出或文档清空时调用 `clearSilently()`。
- **相互转换**：
  - 鼠标屏幕坐标 → `GeometryPicker.intersect()`（`THREE.Raycaster` + NDC 2D 距离与拓扑优先级排序）或 `Boxcaster` → `Selectable` → 写入 `Selection`（ID Set）→ 通过 `TypedSelection` 按需反查 `GeometryDatabase` / `Scene` 返回具体 `visual.*` 对象。
  - `Selection` 变更 → 派发 `selectionChanged` / `hoverDelta` → 驱动 `RenderedSceneBuilder` 高亮与 `Viewport` 的 `OutlinePass`。

### 7.2 捕捉数据（`Snap`、`RaycastableSnap`、`PointSnap`、`AxisSnap`、`PlaneSnap`、`ConstructionPlaneSnap`、`SnapProjection`）

- **所在模块**：`src/editor/snaps/*.ts`、`src/command/SnapIndicator.ts`、`src/command/SnapPresenter.ts`、`src/command/point-picker/PointPicker.ts`
- **生命周期**：
  - **持久化捕捉源（`SnapManager`）**：监听场景物体增删，为实体顶点、边中点、圆心、曲线交点生成 `PointSnap` 存入 `id2snaps`（受 `SnapMemento` 撤销管理）；施工平面（`ConstructionPlaneSnap`）存放在 `PlaneDatabase` 与各 `Viewport`。
  - **临时交互捕捉（`PointPicker` / `SnapPicker`）**：命令启动时动态生成轴线捕捉（`AxisSnap`，含 `Line2` 辅助线）与投影约束，通过 `SnapPresenter` 挂入 `editor.helpers.scene` 展示，选点完成或命令取消时经 `CompositeDisposable` 摘除。
- **相互转换**：
  - 内核/视图几何（`Solid`/`Curve`/`Face`/`CrossPoint`） → `SnapManager` 提取 → `Snap[]` → `SnapPicker`（射线相交 + 约束投影）→ `SnapProjection { position: Vector3, orientation: Quaternion }` → 输入至命令工厂（如 `LineFactory`、`BoxFactory`、`MoveFactory`）。

### 7.3 Gizmo 与视口状态数据（`AbstractGizmo`、`ProxyCamera`、`Viewport`）

- **所在模块**：`src/command/AbstractGizmo.ts`、`src/util/Helpers.ts`、`src/components/viewport/Viewport.tsx`、`ProxyCamera.ts`
- **生命周期**：
  - **`AbstractGizmo`**：命令执行时实例化（含 `handle` 可见组与 `picker` 不可见拾取组），`execute()` 期间挂载至 `editor.helpers.scene`，命令结束/中断时由 `CompositeDisposable` 从辅助场景摘除。
  - **`ProxyCamera` / `Viewport`**：随视口 DOM 元素挂载创建，内部持有 `PerspectiveCamera` 与 `OrthographicCamera` 两个相机实例无缝切换；关闭视口时由 `Viewport.dispose()` 统一释放 `EffectComposer`、`OutlinePass` 与控制器。
- **相互转换**：
  - 鼠标 2D 事件 → `GizmoStateMachine` 投影到 3D 平面/轴线 → 标量/向量/旋转增量参数 → 回调 `GeometryFactory.update()`。
  - `ProxyCamera` + `OrbitControls.target` + `ConstructionPlaneSnap` ↔ `ViewportMemento`（`CameraMemento` + `ConstructionPlaneMemento`）↔ `Crane3DJSON.viewports`。

---

## 8. 历史快照与持久化序列化数据

### 8.1 撤销/重做快照数据（`Memento` 及 11 个子 Memento）

- **所在模块**：`src/editor/History.ts`
- **数据结构**：顶层 `Memento` 聚合 `version` 与 8 个核心子快照（`GeometryMemento`、`EmptyMemento`、`SceneMemento`（含 `NodeMemento` + `GroupMemento`）、`MaterialMemento`、`SelectionMemento`、`SnapMemento`、`CrossPointMemento`、`CurveMemento`）；视口另含 `ViewportMemento`（`CameraMemento` + `ConstructionPlaneMemento`）。
- **生命周期**：
  1. **创建**：命令执行前由 `EditorOriginator.saveToMemento()` 拍取 `before` 快照，提交后由 `History.add()` 拍取 `after` 快照压入 `_undoStack`（其中 `GeometryMemento` 会对所有 `HandleRef` 执行 `retain()`）。
  2. **恢复**：`History.undo()` / `redo()` 弹出快照并按严格依赖顺序调用 `EditorOriginator.restoreFromMemento()`（`db` → `empties` → `scene` → `selection` → `crosses` → `snaps` → `curves`）。
  3. **销毁**：当新操作压栈清空 `_redoStack` 或执行 `History.clear()` 时，调用 `Memento.dispose()` → `GeometryMemento.dispose()` 释放所持有的 `HandleRef`。
- **相互转换**：
  - 各数据库运行时状态 ↔ 不可变 `Memento`（浅拷贝 `Map`/`Set` + 句柄引用计数）。
  - `Memento` ↔ 磁盘 `.crane` 文档（见下节）。

### 8.2 持久化文件与外部交换格式（`.crane`、`CRDB` v2 `.smb`、STEP/IGES/SAT/Parasolid/OBJ）

- **所在模块**：`src/editor/serialization/Crane3DDocument.ts`、`Backup.ts`、`src/editor/ImporterExporter.ts`、`src/commands/export/ExportFactory.ts`
- **数据结构**：
  - **`.crane` 原生文档（v2 / SMLib）**：主文件为 `Crane3DJSON`（含 `asset: { schemaVersion: 2, kernel: 'smlib' }`、`db.uri`、`viewports`、`materials`、`nodes`、`groups`、`images`、`empties`），几何体独立存储为配套的 `.smb` 二进制包（`CRDB` v2 格式：`12 字节头 ['CRDB', version=2, count]` + 若干 `[uint32 length, smlib_smb_bytes]` 分块，由 `GeometryMemento.serializeWithVersions()` 生成）。
  - **外部交换格式**：导入/导出支持 `.smb`、`.stp`/`.step`、`.igs`/`.iges`、`.sat`、`.x_t`/`.x_b`（走 SMLib `kernel.io`）；网格导出支持 `.obj`（走 `ExportFactory` + `OBJExporter`）；参考图导入支持 `.png`/`.jpg`/`.jpeg`。
- **生命周期**：
  - 保存或自动备份（`Backup.ts`）时从当前 `Memento` 写出至磁盘；打开/导入时从磁盘读入 `Buffer`/JSON，经反序列化重建内核 `HandleRef` 与 Three.js `VisualModel` 后，临时 `Buffer` 由 V8 GC 回收。
- **相互转换**：
  - 保存：`EditorOriginator` → `Memento` → `db.serializeWithVersions()`（`CRDB` v2 二进制）+ `Crane3DJSON` → 磁盘文件。
  - 打开：`Crane3DJSON` + `geometryBuffer` → `Crane3DDocument.load()` → 按序恢复 `viewports` → `materials` → `db.deserialize()`（重建 `HandleRef` 与 `visual.Item`）→ `images` → `empties` → `scene` → `contours.rebuild()`（重算草图区域）。

---

## 9. 核心数据相互转换速查总表

| 源数据类型 | 目标数据类型 | 核心转换入口 | 所在模块 |
| :--- | :--- | :--- | :--- |
| `THREE.Vector3` / `Vec3Like` | `Vec3` (`[x,y,z]`) | `toVec3()` / `fromVec3()` | `src/kernel/types.ts` |
| `RawHandle` | `HandleRef`（引用计数） | `new HandleRef(raw, disposer)` | `src/kernel/smlib/handle-ref.ts` |
| `HandleRef` (`solid`/`region`) | `KernelMeshData` | `CachedSerialMeshCreator.createKernelMesh()` | `src/editor/MeshCreator.ts` |
| `HandleRef` (`curve`) | `Float32Array` 采样点 | `getKernel().curves.sampleCurve()` | `src/kernel/smlib/curves.ts` |
| `KernelMeshData` / `Float32Array` | `visual.Solid` / `SpaceInstance` / `PlaneInstance` | `SolidBuilder.fromKernelMesh()` / `SpaceInstanceBuilder.fromKernelCurve()` / `PlaneInstanceBuilder.fromKernelMesh()` | `src/visual_model/VisualModelBuilder.ts` |
| `visual.Item` | `HandleRef` | `GeometryDatabase.lookupHandle()` | `src/editor/GeometryDatabase.ts` |
| `visual.CurveEdge` | `visual.SpaceInstance<Curve3D>` | `GeometryDatabase.duplicate(edge)` → `extractEdgeCurve()` | `src/editor/GeometryDatabase.ts` |
| `visual.CurveEdge[]` | 高亮 `LineSegments2` / `THREE.Line` | `CurveGroup.slice(edges, kind)` | `src/visual_model/VisualModel.ts` |
| `visual.Solid` | 轮廓渲染对象 `THREE.Object3D` | `Solid.outline` (`computeOutline()`) | `src/visual_model/VisualModel.ts` |
| 共面 `SpaceInstance<Curve3D>[]` | 自动 `PlaneInstance<Region>` | `ContourManager` + `PlanarRegionExtractor` | `src/editor/curves/` |
| 图片 `Buffer` | `THREE.Texture` → `ImageEmpty` | `Images.add()` → `Empties.addImage()` | `src/editor/Images.ts`、`Empties.ts` |
| `NodeItem` | `NodeKey` (`string`) | `Nodes.key()` / `Nodes.dekey()` | `src/editor/Nodes.ts` |
| 屏幕坐标 `(x, y)` | `Selectable` / `SnapProjection` | `GeometryPicker.intersect()` / `SnapPicker` | `src/visual_model/GeometryPicker.ts`、`src/editor/snaps/` |
| `EditorOriginator` 运行时状态 | `Memento`（撤销快照） | `saveToMemento()` / `restoreFromMemento()` | `src/editor/History.ts` |
| `Memento` | `.crane` JSON + `CRDB` v2 `.smb` | `Crane3DDocument.serialize()` / `Crane3DDocument.load()` | `src/editor/serialization/Crane3DDocument.ts` |
| `HandleRef` (`solid`) | Wavefront `.obj` 文本 | `ExportFactory.doCommit()` + `OBJExporter.parse()` | `src/commands/export/ExportFactory.ts` |

---

## 10. 端到端数据视角：事件 → 交互逻辑 → 几何计算 → 显示数据全链路

从数据生产与消费的视角看，Crane3D 的一次典型交互（例如拖拽拉伸、倒角或移动）由 4 个解耦层通过**数据结构 + `EditorSignals` 信号总线**串联起来：

```mermaid
flowchart TB
    E["1. 输入事件层 (DOM / Keymap)<br/>pointermove / pointerdown / keydown"]
    I["2. 交互逻辑层 (ViewportControl / Gizmo / PointPicker / Selection)<br/>屏幕坐标 → Raycaster / SnapPicker → 3D 增量参数 / Selectable / SnapProjection"]
    G["3. 几何计算层 (GeometryFactory + SMLib Kernel)<br/>参数 → 状态机(updating/hasNext) → HandleRef → tessellate('preview'/'standard')"]
    D["4. 显示数据层 (VisualModel / RenderedSceneBuilder / Viewport)<br/>TemporaryObject / visual.Item / Outline / Highlight → EditorSignals → 7-Pass 合成"]

    E -->|"坐标/按键事件"| I
    I -->|"更新参数触发 factory.update() / commit()"| G
    I -->|"更新选区/悬停/辅助线"| D
    G -->|"产出 TemporaryObject(temporaryObjects/phantomObjects)<br/>或正式 visual.Item(geometryModel)"| D
    D -->|"signals.factoryUpdated / gizmoChanged / hoverDelta<br/>→ setNeedsRender() → 下一帧 rAF 渲染"| E
```

### 各环节的数据交接与生命周期职责

| 阶段 | 核心模块 | 输入数据 | 产出数据 | 关键信号（驱动下游） |
| :--- | :--- | :--- | :--- | :--- |
| **1. 事件采集** | `Viewport`、`KeyboardEventManager`、`ViewportControlMultiplexer` | DOM `PointerEvent` / `KeyboardEvent`、快捷键映射 | 归一化屏幕坐标 NDC `Vector2`、模态命令名 | `viewportActivated` |
| **2. 交互逻辑** | `ViewportSelector`、`AbstractGizmo`、`PointPicker`、`SnapPicker` | NDC 坐标 + `scene.selectableObjects` + `helpers.scene` + `SnapManager` | `Selectable` 集合、`SnapProjection`、Gizmo 标量/向量增量、辅助线（`helpers.scene`） | `selectionChanged`、`hoverDelta`、`gizmoChanged`、`pointPickerChanged` |
| **3. 几何计算** | `GeometryFactory`、`GeometryDatabase`、`SmlibKernel`、`CachedSerialMeshCreator` | 原 `visual.Item` 对应的 `HandleRef` + 交互参数 | **预览期**：临时 `HandleRef` + `TemporaryObject`（`temporaryObjects` / `phantomObjects`）<br>**提交期**：正式 `HandleRef` + `visual.Item` + `Memento` | `temporaryObjectAdded`、`factoryUpdated`、`factoryCommitted`、`objectAdded` / `objectReplaced` / `objectRemoved`、`historyAdded` |
| **4. 显示装配与渲染** | `RenderedSceneBuilder`、`Viewport`、`EffectComposer` | `scene.visibleObjects`、`db.temporaryObjects`、`db.phantomObjects`、`helpers.scene`、`Selection` | 面多材质 `groups`、边切片 `LineSegments2`、`Solid.outline`、7 个 RenderPass 合成帧 | `renderPrepared`（同步 `LineMaterial.resolution`）→ Canvas 画面输出 |

关于 `Viewport` 中 7 个 RenderPass 各自消费的数据对象、深度清空规则与合成原理，详见 [docs/topics/visulizatoin.md](Topic-visulizatoin) 第 5 节。
