# Crane3D 事件系统架构与全流程深度调研

> **核心设计原则与端到端驱动闭环（概要）**
>
> 抛开底层 API 细节，Crane3D 的事件系统遵循三条核心原则：**（1）输入归口与上下文路由**——把键盘、鼠标、滚轮、UI 按钮和系统菜单全部归一化为带上下文的语义事件，依据“鼠标悬停位置 + 当前命令状态”动态路由，而非依赖传统的窗口焦点切换；**（2）局部互斥与全局广播分离**——3D 视口内的高频竞争交互（轨道导航、选点、框选、手柄拖拽）在局部通过仲裁与互斥锁就地消解，跨模块的状态变化则统一通过全局信号总线松耦合广播；**（3）事件订阅随生命周期自清理**——命令、拖拽和弹窗挂载的瞬态监听全部绑定生命周期句柄，结束即回收。
>
> 在这套原则下，软件形成了清晰的 **“输入 → 命令 → 几何 → 显示”单向驱动闭环**：外部输入首先被路由并激活某个具体建模命令（`Command`）；命令本身不直接碰底层键鼠监听，而是以声明式/异步编排的方式组合 **选点器（`PointPicker`）、3D 操纵手柄（`AbstractGizmo`）和参数面板（`AbstractDialog`）** 三类交互原语来消费事件，将用户的拖拽、捕捉和输入实时翻译为建模参数；参数随即驱动 **几何工厂（`GeometryFactory`）** 调用 SMLib 内核高频生成临时预览几何（并在确认时提交入库、写入撤销栈）；最后，几何库与选择库的状态变动通过 **全局信号（`EditorSignals`）** 广播出去，由渲染层（`RenderedSceneBuilder` / `Viewport`）与各 UI 面板被动消费，自动完成 Three.js 画面刷新、高亮反馈与界面同步。每个具体功能的交互设计，最终都落脚于“在命令中组合交互原语 → 驱动对应几何工厂 → 依赖信号自动刷新显示”这一统一范式。

本文从底层 HTML DOM 原生事件服务出发，自底向上系统梳理 Crane3D 的五层事件机制、核心模块与各 UI 窗口组件的事件生产/消费关系、6 条核心端到端事件流以及焦点管理机制。

> 相关专题文档：
> - 渲染与 Three.js 管线：`docs/topics/visulizatoin.md`
> - 数据模型与生命周期：`docs/topics/data.md`
> - GPU 资源释放与性能测试方案：`docs/todo/threeissues.md`

---

## 1. 五层事件架构全景

CAD 软件同时面对桌面窗口系统（Electron）、Web UI 组件树（HTML/Preact Custom Elements）、快捷键上下文路由（同一按键在不同命令/视口下含义不同）、3D 视口内多交互控制器抢占（轨道旋转 vs 选点捕捉 vs Gizmo 拖拽 vs 框选）以及跨模块松耦合状态同步等复杂需求。Crane3D 为此构建了**五层协同的事件体系**：

```mermaid
flowchart TB
    subgraph L1["第一层：操作系统与 HTML DOM 基础服务"]
        OS["Electron 主进程 (ipcMain / 原生菜单 / 窗口)"]
        DOM_WIN["window (keydown / keyup / pointer / wheel / resize / load / error)"]
        DOM_DOC["document (dragover / drop / webglcontextlost / 瞬态拖拽 pointermove·up)"]
        DOM_EL["Canvas & Custom Elements (renderer.domElement / CustomEvent 冒泡)"]
    end

    subgraph L2["第二层：Atom 风格热键与命令路由层"]
        KEM["KeyboardEventManager (Hover-Target 覆写 / 右键→mouse2 / 滚轮→wheel)"]
        KM["KeymapManager (@crane3d/cad-keymap CSS 选择器匹配)"]
        CR["CommandRegistry (window 捕获 → 手动冒泡 + CSS 特异性分发)"]
    end

    subgraph L3["第三层：局部 3D 控制器仲裁层 (THREE.EventDispatcher)"]
        MUX["ViewportControlMultiplexer (points / selector 多路复用与 winner 竞选)"]
        ORB["OrbitControls (start / change / end)"]
        GIZ["AbstractGizmo & Helper (start / end / interrupt)"]
    end

    subgraph L4["第四层：全局发布/订阅信号总线 (EditorSignals)"]
        SIG["EditorSignals (62 个强类型 Signal，连接 47 个模块)"]
    end

    subgraph L5["第五层：订阅生命周期管理 (event-kit)"]
        DISP["CompositeDisposable / Disposable / CancellableRegisterable"]
    end

    OS -- "ipcRenderer.on('menu-command')" --> DOM_EL
    DOM_WIN --> KEM --> KM -- "dispatchEvent(CustomEvent)" --> CR
    DOM_EL -- "bubbles: true" --> CR
    DOM_EL --> MUX
    DOM_EL --> ORB
    DOM_EL --> GIZ
    DOM_DOC --> MUX
    DOM_DOC --> GIZ
    CR --> SIG
    MUX --> SIG
    ORB --> SIG
    GIZ --> SIG
    SIG --> DOM_EL
    DISP -. "统一销毁监听与订阅" .-> L1
    DISP -. "统一销毁命令注册" .-> L2
    DISP -. "统一销毁信号订阅" .-> L4
```

### 五种事件机制职责对比

| 层级 / 机制 | 实现依赖 / 核心文件 | 通信范围 | 同步/异步 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| **1. HTML DOM 原生事件与 `CustomEvent`** | 浏览器 DOM API（20 个文件直接调用 `addEventListener`） | DOM 节点树（捕获/冒泡） | 同步 | 原始键鼠输入、文件拖放、组件间冒泡通知（如菜单项触发命令、Outliner 节点事件） |
| **2. Electron IPC** | `electron` (`ipcMain` / `ipcRenderer`) | 主进程 ↔ 渲染进程 | 异步为主（启动阶段含 `sendSync`） | 窗口最小化/最大化/关闭、系统文件对话框、原生菜单命令下发、诊断日志与内存采集 |
| **3. Atom 命令与热键系统** | `KeyboardEventManager.ts`、`@crane3d/cad-keymap`、`CommandRegistry.ts` | 全局输入 → DOM 上下文目标 | 同步分发 | 快捷键/右键/滚轮/菜单统一映射为语义化命令名（如 `command:center-box`、`edit:undo`） |
| **4. 全局信号总线 (`EditorSignals`)** | `signals` 库、`src/editor/EditorSignals.ts`（62 个信号，47 个文件使用） | 跨模块广播（Editor、Viewport、Scene、UI） | 同步回调 | 几何增删、选择集变化、命令/工厂状态变更、捕捉反馈、历史快照、视口激活 |
| **5. Three.js `EventDispatcher`** | `three` (`THREE.EventDispatcher`)、`ViewportControl.ts`、`OrbitControls.ts`、`AbstractGizmo.ts` | 单个视口内控制器之间 | 同步回调 | 视口内控制器互斥锁（轨道导航、选点、框选、Gizmo 拖拽之间的 `start`/`end`/`change` 协调） |

---

## 2. 第一层：HTML DOM 基础事件服务与 Electron IPC 桥接

### 2.1 `window` 级全局事件

| 注册位置 | 监听事件 | 捕获/选项 | 处理逻辑与后续流向 |
| :--- | :--- | :--- | :--- |
| `src/renderer.ts` | `error`、`unhandledrejection` | 默认 | 写入 `logger.error('Renderer', ...)` 诊断日志 |
| `src/editor/Editor.ts` | `resize`、`load` | 默认 | 转发为全局信号 `signals.windowResized`、`signals.windowLoaded` |
| `src/components/viewport/KeyboardEventManager.ts` | `keydown`、`keyup`、`pointerdown`、`pointermove`、`wheel`（及瞬态 `pointerup`） | `wheel` 使用 `{ capture: true, passive: false }` | 维护 `lastTarget`，并将键盘/右键短按/滚轮统一送入 `KeymapManager` |
| `src/components/atom/CommandRegistry.ts` | 每个已注册的命令名（动态注册） | `useCapture = true` | 在捕获阶段拦截所有命令 `CustomEvent`，接管并执行自定义冒泡分发 |

### 2.2 `document` 级事件：瞬态拖拽捕获与全局拖放

Crane3D 在 `document` 上严格区分**常驻监听**与**拖拽期瞬态监听**：

1. **常驻监听**：
   - `src/renderer.ts`：监听 `webglcontextlost` / `webglcontextrestored`（捕获阶段）记录 WebGL 上下文丢失与恢复；监听 `dragover`（`preventDefault` + `stopPropagation`）与 `drop`（通过 `webUtils.getPathForFile` 过滤 `.crane` 及支持格式，直接调用 `editor.openFile()` 或 `editor.import()`）。
2. **拖拽期瞬态监听（Pointer Capture 模式）**：
   - 当用户在画布、Gizmo、数值拖拽条或分屏分隔条上按下鼠标（`pointerdown`）时，才在 `document` 上动态挂载 `pointermove` 和 `pointerup`；松开鼠标（`pointerup`）时立即移除。
   - **使用模块**：`ViewportControl.ts`、`AbstractGizmo.ts`（同时在 `domElement.ownerDocument` 监听 `keydown`）、`PointPicker.ts`、`NumberScrubber.tsx`、`Pane.tsx`（`PaneResizeHandle`）、`MenuManager.ts`。
   - **设计意图**：既保证鼠标拖出 Canvas 或面板边界后拖拽不中断，又避免空闲时 `document` 上堆积大量高频 `pointermove` 回调。

### 2.3 `renderer.domElement` 与 Web Components（Custom Elements）

Crane3D 的所有 UI 面板与视口均为原生 Web Components（`customElements.define('crane3d-...', ...)`），内部结合 Preact 渲染，通过原生 DOM 事件接收输入，并通过 **`CustomEvent({ bubbles: true })`** 向上冒泡触发命令或通知父组件：

| 发送模块 | 触发节点 | 派发的 `CustomEvent` | 消费者 / 处理方式 |
| :--- | :--- | :--- | :--- |
| `TitleBar.tsx` | 菜单项 `<li>` (`data-command`) | `new CustomEvent(command, { bubbles: true })` 与 `closeMenu` | `CommandRegistry` 捕获执行 `file:*` / `settings:orbit-controls:*`；`Menu` 关闭弹窗 |
| `Editor.ts` | `activeViewport?.domElement ?? document.body` | `new CustomEvent(args[0], { bubbles: true })` | 将 Electron 主进程发来的 `menu-command` IPC 桥接进 `CommandRegistry` |
| `AbstractGizmo.ts` / `CompositeGizmo.ts` | `activeViewport.renderer.domElement` | 命令 `CustomEvent`（如确认/切换模式） | `CommandRegistry` 在当前活动视口作用域内分发 |
| `OutlinerItems.tsx` | 树节点元素 | `expand`、`select`、`hover` | 冒泡至父级 `Outliner` 组件处理展开、选中与悬停同步 |
| `NumberScrubber.tsx` | 数值输入控件 | 值变更/拖拽完成自定义事件 | 冒泡至 `AbstractDialog` 更新 `GeometryFactory` 参数并触发重算 |

> 全代码库直接调用 `addEventListener` 的文件共 **20 个**，频次最高的是 `Viewport.tsx`(7)、`KeyboardEventManager.ts`(6)、`OrbitControls.ts`(6)、`PointPicker.ts`(6)、`renderer.ts`(6)、`AbstractGizmo.ts`(5)、`NumberScrubber.tsx`(5)、`ViewportControl.ts`(5)。

### 2.4 Electron IPC 双向通道汇总

| 方向 | 通道名 | 调用方式 | 发送方 → 接收方 | 作用 |
| :--- | :--- | :--- | :--- | :--- |
| Renderer → Main | `startup-stage` | `ipcRenderer.sendSync` | `renderer.ts` → 主进程 | 同步上报启动里程碑（kernel/config/editor/ui/backup） |
| Renderer → Main | `window-event` | `ipcRenderer.send` | `TitleBar.tsx` → 主进程 | 窗口控制：`window-minimize`、`window-maximize`、`window-close`、`window-reload` |
| Renderer → Main | `show-open-dialog` / `show-save-dialog` | `ipcRenderer.invoke` | `Editor.ts` → 主进程 | 唤起系统原生文件打开/保存对话框 |
| Renderer → Main | `reload` | `ipcRenderer.send` | 渲染进程 → 主进程 | 重新加载应用窗口 |
| Renderer → Main | `diag:log` / `diag:log-sync` / `diag:memory` / `diag:export-report` / `diag:open-logs` | `send` / `sendSync` / `invoke` | `Logger.ts` / `DiagnosticsMonitor.ts` → 主进程 | 诊断日志落盘、内存快照、导出诊断包与打开日志目录 |
| **Main → Renderer** | **`menu-command`** | `webContents.send` → `ipcRenderer.on` | 主进程原生菜单 → `Editor.ts:291` | **转换为 DOM `CustomEvent(args[0], { bubbles: true })`** 派发至当前活动视口或 `document.body`，实现原生菜单与快捷键完全走同一套 `CommandRegistry` 路由 |

---

## 3. 第二层：Atom 风格热键与命令分发系统

Crane3D 借鉴了 Atom 编辑器的事件路由理念，由 `KeyboardEventManager`、`KeymapManager`（`@crane3d/cad-keymap`）和 `CommandRegistry` 三者组成核心命令管道。

### 3.1 `KeyboardEventManager`（`src/components/viewport/KeyboardEventManager.ts`）

它是全局输入的“翻译器与路由器”，监听 `window` 上的键鼠事件并做了 **3 项专为 3D CAD 打造的改造**：

1. **Hover-Target 覆写机制（鼠标悬停优先于焦点）**：
   - 在 `pointermove` 中持续记录 `lastTarget = e.target`。
   - 当用户按下键盘（`keydown`/`keyup`，自动忽略 `event.repeat` 长按连发）时，覆写事件目标指向 `lastTarget` 后再交由 `KeymapManager.handleKeyboardEvent()` 处理。
   - **价值**：在多视口或视口+大纲视图并排布局中，用户只需把鼠标移到某个视口或面板上方直接按键（如按 `1`/`3`/`7` 切视角、按 `X` 删除），无需先点击获取焦点。
2. **右键短按合成为 `mouse2` 键盘事件**：
   - 监听 `pointerdown`（`button === 2`），记录按下时间戳与坐标，并临时挂载 `pointerup`。
   - 若松开时**耗时 `< 200ms` 且位移 `< 4px`**，判定为右键点击（而非右键拖拽旋转视角），通过 `pointerEvent2keyboardEvent()` 合成一个键名为 `mouse2` 的 `KeyboardEvent` 送入 `KeymapManager`。
   - **价值**：使右键短按可以像回车键一样通过 keymap 灵活绑定为 `command:finish`（确认命令），与右键拖拽导航互不冲突。
3. **滚轮捕获期合成为 `wheel+up` / `wheel+down`**：
   - 以 `{ capture: true, passive: false }` 在 `window` 捕获阶段拦截 `wheel` 事件，通过 `wheelEvent2keyboardEvent()` 合成 `wheel+up` 或 `wheel+down` 键盘事件交给 `KeymapManager`。
   - 同时覆写 `stopPropagation()`：如果当前激活的命令绑定了滚轮快捷键（如倒角命令中滚动滚轮增减分段数），命令消费该事件并调用 `stopPropagation()`，就能**在到达 `OrbitControls` 之前截断滚轮事件**，防止画布意外缩放。

### 3.2 `KeymapManager`（`@crane3d/cad-keymap`）与命令上下文

- 启动时 `ConfigFiles.loadKeymap(editor.keymaps)` 加载默认与用户自定义热键表。
- 当命令启动时，`CommandExecutor.decorateBody()` 会设置 `document.body.setAttribute("command", command.identifier)`（结束时移除）。
- `KeymapManager` 依据 `event.target` 及其祖先 DOM 树匹配 CSS 选择器（例如 `crane3d-viewport`、`[command='center-box'] crane3d-viewport`、`crane3d-outliner`），匹配成功后在目标节点上调用 `target.dispatchEvent(new CustomEvent(commandName, { bubbles: true }))`。

### 3.3 `CommandRegistry`（`src/components/atom/CommandRegistry.ts`）

- 维护两张命令监听表：
  - `inlineListenersByCommandName`: `WeakMap<HTMLElement, InlineListener[]>`（直接绑定在具体 DOM 元素实例上，如某个 `Viewport` 或 `OutlinerElement`）。
  - `selectorBasedListenersByCommandName`: 按 CSS 选择器绑定的监听器集合（如 `'crane3d-viewport'`、`document.body`）。
- 每当有新命令名注册时，`CommandRegistry` 在 `window`（`rootNode`）上添加一个 **`useCapture = true` 的捕获监听器**。
- 当命令 `CustomEvent` 触发时，`handleCommandEvent()` 接管传播流程：从 `event.target` 开始，沿 `parentNode` 逐级手动向上遍历至 `window`：
  1. 在每一层节点上，收集匹配的内联监听器与 CSS 选择器监听器；
  2. 使用 `clear-cut` 按 **CSS 选择器特异性（Specificity）** 降序排序执行；
  3. 严格响应 `event.stopPropagation()`、`event.stopImmediatePropagation()` 与 `event.preventDefault()`。

#### 主要命令注册作用域

| 注册作用域 | 注册位置 | 典型命令 |
| :--- | :--- | :--- |
| `document.body` | `Editor.registerCommands()`、`SelectionCommandRegistrar` | `file:new` / `open` / `save` / `save-as` / `import`、`edit:undo` / `redo` / `copy` / `paste`、`settings:orbit-controls:*`、选择模式切换命令 |
| `viewport.domElement` | `Viewport.tsx` | `viewport:navigate:*`、`viewport:focus`、`viewport:toggle-orthographic`、`viewport:toggle-edges`、`viewport:grid:*` |
| `'crane3d-viewport'`（瞬态） | `CommandExecutor.execute()` | 命令执行期间动态注册 `command:finish`、`command:abort`，命令结束即注销 |
| `'crane3d-viewport'`（瞬态） | `AbstractGizmo.ts` | Gizmo 激活期间注册 `gizmo:finish` |
| `OutlinerElement` | `Outliner.tsx` | `command:delete`、`command:hide-selected`、`command:group-selected`、`command:export` 等 11 个大纲上下文命令 |

---

## 4. 第三层：全局发布/订阅信号总线（`EditorSignals`）

`src/editor/EditorSignals.ts` 使用 `signals` 库定义了 **62 个强类型信号**，作为 `editor.signals` 挂载在 `Editor` 实例上，被全库 **47 个文件** 使用，是解耦数据层、交互层、渲染层与 UI 层的核心中枢。

### 信号高频使用模块排行（按 `signals.<name>.(dispatch|add|addOnce)` 出现次数）

`Viewport.tsx` (34) > `SelectionDatabase.ts` (29) > `RenderedSceneBuilder.ts` (12) > `Scene.ts` (11) > `AbstractGizmo.ts` (10) > `SnapManager.ts` (10) > `PointPicker.ts` (8) > `Editor.ts` (8) > `GeometryFactory.ts` (8) > `Nodes.ts` (6) / `ChangeSelectionExecutor.ts` (6) / `CommandExecutor.ts` (6) / `Dialog.tsx` (6) / `GeometryDatabase.ts` (6)。

### 62 个信号分类全表

#### (1) 几何、场景图与可见性/图层（21 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `objectAdded` | `GeometryDatabase` | `Scene`、`SnapManager`、`Viewport` | 正式几何体（Solid/Curve/Region）入库 |
| `objectRemoved` | `GeometryDatabase` | `Scene`、`SelectionDatabase`、`SnapManager`、`Viewport` | 正式几何体移出数据库 |
| `objectReplaced` | `GeometryDatabase` | `Scene`、`SelectionDatabase`、`SnapManager`、`Viewport` | 几何体被新版本替换（编辑/布尔运算） |
| `temporaryObjectAdded` | `GeometryDatabase` | `Viewport` | `GeometryFactory` 生成临时预览几何体 |
| `emptyAdded` / `emptyRemoved` | `Empties` | `Scene`、`SelectionDatabase`、`Viewport` | 参考图等 Empty 对象增删 |
| `objectNamed` | `Nodes` | `Outliner` | 节点重命名 |
| `objectHidden` / `objectUnhidden` | `Scene` | `SelectionDatabase`、`Viewport`、`Outliner` | 节点隐藏或显示 |
| `objectSelectable` / `objectUnselectable` | `Scene` | `SelectionDatabase`、`Outliner` | 节点锁定（不可选）或解锁 |
| `groupCreated` / `groupDeleted` / `groupChanged` | `Groups` / `Scene` | `SelectionDatabase`、`Outliner` | 分组创建、删除或层级变更 |
| `sceneGraphChanged` | `Scene`、`Nodes`、`Groups` | `Outliner`、`Viewport` | 场景树结构或属性汇总变更 |
| `itemMaterialChanged` | `Nodes` / `Scene` | `RenderedSceneBuilder`、`Viewport` | 对象材质变更 |
| `contoursChanged` | `GeometryDatabase` | `Viewport`、`RenderedSceneBuilder` | 曲线轮廓集合更新 |
| `creatorChanged` | `Editor` / `Creators` | `Creators` UI | 对象创建者参数信息变更 |
| `typeDisabled` / `typeEnabled` | `Scene` | `Viewport`、`Outliner` | 按对象类型批量开关显示 |
| `visibleLayersChanged` | `LayerManager` | `Viewport`、`RenderedSceneBuilder` | Three.js 可见渲染图层切换 |

#### (2) 选择与悬停状态（9 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `objectSelected` / `objectDeselected` | `SelectionDatabase` | `RenderedSceneBuilder`、`Viewport` | 单个实体或子拓扑（Face/Edge/Vertex）选中/取消 |
| `objectHovered` / `objectUnhovered` | `SelectionDatabase` | `RenderedSceneBuilder`、`Viewport` | 鼠标悬停进入/离开实体或子拓扑 |
| `selectionChanged` | `SelectionDatabase`、`ChangeSelectionExecutor` | `Viewport`、`Toolbar`、`Palette`、`Creators` | 选择集整体更新（含 `{ selection, point }`） |
| `selectionDelta` | `SelectionDatabase` | `Outliner`（自动展开父分组）、`RenderedSceneBuilder` | 增量选择变化（`added` / `removed`） |
| `hoverDelta` | `SelectionDatabase` | `RenderedSceneBuilder`、`Viewport` | 增量悬停变化 |
| `hovered` | `SelectionDatabase` | `Viewport` | 悬停对象刷新 |
| `selectionModeChanged` | `SelectionDatabase` | `Viewport`、`Toolbar`、`LayerManager` | 选择粒度切换（Solid / Face / Edge / Vertex） |

#### (3) 命令、工厂、Gizmo 与对话框（15 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `commandStarted` | `CommandExecutor` | `Viewport`、`Keybindings`、`Prompt` | 新交互命令开始执行 |
| `commandFinishedSuccessfully` | `CommandExecutor` | `History`（可选）、`Viewport` | 命令正常提交完成 |
| `commandEnded` | `CommandExecutor` | `Outliner`、`Viewport`、`Keybindings` | 命令结束（无论成功或取消） |
| `factoryUpdated` | `GeometryFactory` | `Dialog`（清除错误态）、`Viewport` | 工厂 `update()` 计算成功并生成新预览 |
| `factoryUpdateFailed` | `GeometryFactory` | `Dialog`（标红告警） | 几何内核计算失败/参数非法 |
| `factoryCommitted` | `GeometryFactory` | `Dialog`（重置）、`Viewport` | 工厂 `commit()` 将临时几何转为正式实体 |
| `factoryCancelled` | `GeometryFactory` | `Dialog`（重置）、`Viewport` | 工厂 `cancel()` 清理临时预览 |
| `pointPickerChanged` | `PointPicker` | `Viewport`、`SnapOverlay` | 选点器状态或候选点变化 |
| `gizmoChanged` | `AbstractGizmo` | `Viewport` | Gizmo 拖拽产生变换增量 |
| `quasimodeChanged` | `Quasimode` | `Viewport`、`Keybindings` | 准模式（按住修饰键临时进入的模式）切换 |
| `modifiersLoaded` | `CommandExecutor` / `ModifierManager` | `Viewport`、`UI` | 修改器堆栈加载完成 |
| `dialogAdded` / `dialogRemoved` | `AbstractDialog` | `Dialog` UI 组件 | 挂载或卸载命令参数对话框 |
| `keybindingsRegistered` / `keybindingsCleared` | `Keybindings` / 命令 | `Keybindings` 底部提示栏 | 动态刷新当前命令可用快捷键提示 |

#### (4) 捕捉与施工平面（7 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `snapped` | `SnapPresenter` / `PointPicker` | `SnapOverlay`、`Viewport` | 命中捕捉点（端点/中点/圆心/交点等） |
| `snapsAdded` / `snapsCleared` | `SnapManager` | `SnapPresenter`、`Viewport` | 动态捕捉源增删 |
| `snapsDisabled` / `snapsEnabled` | `SnapManager` | `Snaps` UI、`Viewport` | 全局捕捉开关切换 |
| `temporaryConstructionPlaneAdded` | `ConstructionPlaneDatabase` | `Viewport`、`Planes` UI | 添加临时施工平面 |
| `constructionPlanesChanged` | `ConstructionPlaneDatabase` | `Planes` UI、`Viewport` | 施工平面列表变更 |

#### (5) 历史记录、文档与剪贴板（5 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `historyChanged` | `History` | `Viewport`、`Outliner`、`UndoHistory`、`RenderedSceneBuilder` | Undo / Redo 恢复快照后通知全系统刷新 |
| `historyAdded` | `History` | `Backup`（触发自动备份）、`UndoHistory`、`Editor`（标记 `isDirty`） | 压入新的撤销栈节点 |
| `backupLoaded` | `Backup` / `Editor` | `Outliner`、`Viewport`、`RenderedSceneBuilder` | 启动时或打开文件恢复状态完成 |
| `documentChanged` | `Editor` | `TitleBar` | 文件路径或未保存（`isDirty`）状态变化 |
| `clipboardChanged` | `Clipboard` | `Clipboard` UI | 剪贴板内容变更 |

#### (6) 窗口、视口与渲染周期（5 个）
| 信号名 | 主要发送者 | 主要消费者 | 触发时机 |
| :--- | :--- | :--- | :--- |
| `windowResized` | `Editor` | `Viewport`（重算渲染器与相机宽高比） | 浏览器/Electron 窗口尺寸变化 |
| `windowLoaded` | `Editor` | `Viewport` | 窗口初始加载完成 |
| `viewportActivated` | `Viewport` | `Editor`（更新 `activeViewport`）、`ViewportHeader` | 用户与某视口交互，将其设为当前活动视口 |
| `renderPrepared` | `Viewport` | `SnapPresenter` / 辅助叠加层 | 每帧渲染前准备钩子 |
| `moduleReloaded` | 开发热重载逻辑 | 调试/开发模块 | 模块热更新通知 |

---

## 5. 第四层：Three.js `EventDispatcher` 与视口控制器仲裁

在 3D 视口内部，同一个 `<canvas>`（`renderer.domElement`）同时承载了 **轨道导航（`OrbitControls`）**、**对象拾取与框选（`ViewportSelector`）**、**选点捕捉（`ViewportPointControl`）** 以及 **3D 操纵手柄（`AbstractGizmo`）**。为了防止它们同时响应鼠标事件造成冲突，Crane3D 在视口内建立了一套基于 `THREE.EventDispatcher` 的局部状态机与仲裁协议。

### 5.1 `ViewportControl` 指针状态机（`src/components/viewport/ViewportControl.ts`）

`ViewportControl` 继承自 `THREE.EventDispatcher<{ start: {}, end: {} }>`，内部维护状态机：

```mermaid
stateDiagram-v2
    [*] --> none
    none --> hover : pointermove (canvas)
    hover --> hover : pointermove
    none --> down : pointerdown (button === 0)
    hover --> down : pointerdown (button === 0)
    down --> dragging : document pointermove (超过位移阈值)
    dragging --> dragging : document pointermove
    down --> none : document pointerup (判定为 Click / DblClick)
    dragging --> none : document pointerup (结束拖拽，派发 end)
    none --> wheel : wheel 事件
    wheel --> none : 滚轮处理完成
```

- 左键按下（`button === 0`）进入 `down` 状态时，调用 `e.preventDefault()`、`e.stopPropagation()`、`e.stopImmediatePropagation()`，并派发 `start` 事件，同时在 `document` 上挂载临时 `pointermove` / `pointerup`。

### 5.2 `ViewportControlMultiplexer` 多路复用仲裁（`src/components/viewport/ViewportControlMultiplexer.ts`）

- 继承自 `ViewportControl`，内部以有序 `Set<ViewportControl>` 管理多个子控制器（默认包含 `points` 选点控制与 `selector` 对象选择控制）。
- **独占模式 `only(control)`**：当命令激活 `PointPicker` 时调用 `multiplexer.only(points)`，自动禁用其他子控制器并覆盖 `raycasterParams` 射线拾取参数，返回一个 `Disposable` 以便退出时恢复。
- **悬停广播**：`onHover()` 将悬停事件广播给所有已启用的子控制器。
- **点击竞选与导航回退**：
  1. `startClick()` 按注册顺序询问各子控制器，选出第一个接受点击的 `winner`；
  2. 若随后发生拖拽，调用 `winner.startDrag()`；
  3. **关键回退逻辑**：如果 `winner.startDrag()` 返回 `false`（例如点在空白处且非框选模式，或当前配置允许左键拖拽旋转），多路复用器会将此次按下事件**主动交回给 `viewport.navigationControls.onPointerDown()`**，无缝退回为轨道导航！

### 5.3 `Viewport` 控制器互斥与 `event-kit` 生命周期

- **`Viewport.disableControls(except)` / `enableControls()`**：
  - 当 `OrbitControls` 派发 `start` 时，视口调用 `disableControls(navigationControls)` 屏蔽选点/选择/Gizmo，并触发 `signals.viewportActivated.dispatch(this)`；
  - 当 `multiplexer` 派发 `start` 时，`controlStart` 禁用 `navigationControls`；
  - 当 `AbstractGizmo` 开始拖拽（`start`）时，调用 `viewport.disableControls()` 锁死导航与选择；结束（`end`/`interrupt`）时恢复。
- **`event-kit` 确定性清理**：
  - 所有 DOM 监听、`CommandRegistry` 绑定与 `EditorSignals` 订阅均封装在 `CompositeDisposable` / `Disposable`（命令中为 `CancellableRegisterable`）中。
  - 在组件卸载（`disconnectedCallback`）、命令结束/取消或视口销毁时一次性 `dispose()`，从架构上杜绝幽灵监听与内存泄漏。

---

## 6. 核心模块与 UI 窗口组件的事件发送/消费矩阵

### 6.1 核心引擎与 3D 交互模块

| 模块 / 文件 | 消费的事件 / 信号 | 发送的事件 / 信号 | 核心职责 |
| :--- | :--- | :--- | :--- |
| **`Editor`** (`src/editor/Editor.ts`) | `window` (`resize`/`load`)、IPC `menu-command`、`CommandRegistry` (`file:*`/`edit:*`/`settings:*`)、`signals.viewportActivated`、`signals.historyAdded` | DOM `CustomEvent`（桥接 IPC）、`signals.windowResized`、`signals.windowLoaded`、`signals.documentChanged` | 全局协调者：装配子系统、注册全局命令、维护 `activeViewport` 与文档脏状态 |
| **`Viewport`** (`src/components/viewport/Viewport.tsx`) | `renderer.domElement` (`pointermove`)、`Pane.signals.flexScaleChanged`、`OrbitControls`/`multiplexer` (`start`/`change`/`end`)、34 处 `EditorSignals`（几何/选择/命令/窗口/图层） | `signals.viewportActivated`、`signals.renderPrepared`、`CommandRegistry` (`viewport:*`) | 视口容器：控制器互斥协调、驱动 Three.js 7-Pass 渲染循环与相机同步 |
| **`CommandExecutor`** (`src/command/CommandExecutor.ts`) | `CommandRegistry` (`command:finish`、`command:abort`) | `signals.commandStarted`、`signals.commandFinishedSuccessfully`、`signals.commandEnded`；设置 `document.body[command]` 属性 | 命令队列与串行执行器：管理命令生命周期、取消前序命令、同步全局上下文属性 |
| **`AbstractGizmo`** (`src/command/AbstractGizmo.ts`) | `document` (`pointermove`/`pointerup`)、`ownerDocument` (`keydown`)、`CommandRegistry` (`gizmo:finish`)、`EditorSignals` (10 处) | `THREE.EventDispatcher` (`start`/`end`/`interrupt`)、Canvas `CustomEvent`、`signals.gizmoChanged` | 3D 交互手柄：将屏幕拖拽投影为 3D 轴向/平面/旋转增量并驱动 `GeometryFactory` |
| **`PointPicker`** (`src/command/point-picker/PointPicker.ts`) | `ViewportPointControl`（通过 `multiplexer.only()`）、`document` 键盘/修饰键、`EditorSignals` (8 处) | `signals.pointPickerChanged`、`signals.snapped` | 交互选点器：结合射线拾取、施工平面与 `SnapManager` 输出精确 3D 坐标 |
| **`SelectionDatabase`** (`src/selection/SelectionDatabase.ts`) | `signals.objectRemoved`、`signals.objectReplaced`、`signals.objectHidden`、`signals.objectUnselectable`、`signals.groupDeleted` | `objectSelected`/`Deselected`、`objectHovered`/`Unhovered`、`selectionChanged`、`selectionDelta`、`hoverDelta`、`hovered`、`selectionModeChanged` | 选中与悬停状态机：维护多粒度拓扑选择集并对外广播增量变化 |
| **`RenderedSceneBuilder`** (`src/visual_model/RenderedSceneBuilder.ts`) | `objectSelected`/`Deselected`、`objectHovered`/`Unhovered`、`selectionDelta`、`hoverDelta`、`itemMaterialChanged`、`visibleLayersChanged`、`historyChanged`、`backupLoaded` | （驱动 Three.js 场景高亮材质、Outline 与边缘线缓冲更新） | 渲染状态同步器：将选择/悬停/材质事件映射为视觉模型状态变化 |
| **`GeometryDatabase` / `Scene` / `Nodes`** | `GeometryFactory` 提交/取消调用、`objectAdded`/`Removed`/`Replaced` | `objectAdded`/`Removed`/`Replaced`、`temporaryObjectAdded`、`sceneGraphChanged`、`objectHidden`/`Unhidden`、`objectSelectable`/`Unselectable`、`objectNamed` | 几何与场景图真源：变更后立即广播通知渲染器、选择集、捕捉库与 Outliner |
| **`History` / `Backup`** | `edit:undo` / `edit:redo` 命令、`signals.historyAdded` | `signals.historyAdded`、`signals.historyChanged`、`signals.backupLoaded` | 撤销栈与自动持久化：状态回滚后通过 `historyChanged` 通知全系统重建视图 |

### 6.2 各个窗口与 UI 组件（Web Components）

| UI 组件 (`src/components/...`) | 消费的事件 / 信号 | 发送的事件 / 信号 | 交互功能 |
| :--- | :--- | :--- | :--- |
| **`TitleBar`** (`title-bar/TitleBar.tsx`) | `signals.documentChanged`、菜单项 `onClick`、标题栏 `onDblClick`、窗口按钮 `onClick` | `CustomEvent(command, { bubbles: true })`、`CustomEvent('closeMenu')`、IPC `window-event` (`minimize`/`maximize`/`close`) | 自定义无边框窗口标题栏、文件/轨道设置菜单、未保存圆点指示 |
| **`Outliner` & `OutlinerItems`** (`outliner/Outliner.tsx`, `OutlinerItems.tsx`) | `signals.backupLoaded`、`sceneGraphChanged`、`selectionDelta`（自动展开父分组）、`commandEnded`、`historyChanged`；子项冒泡 `expand`/`select`/`hover` | `CommandRegistry` 11 个上下文命令、`Outliner.select()`/`hover()` → `SelectionDatabase`、子项 `CustomEvent` | 场景树大纲视图：与 3D 视口双向同步选中/悬停/可见性/锁定状态 |
| **`Dialog`** (`dialog/Dialog.tsx`) | `signals.dialogAdded`、`dialogRemoved`、`factoryUpdated`、`factoryUpdateFailed`、`factoryCommitted`、`factoryCancelled` | OK/Cancel 按钮调用 `dialog.finish()` / `dialog.cancel()` | 命令参数悬浮窗容器，并根据工厂计算结果切换成功/失败视觉样式 |
| **`NumberScrubber`** (`dialog/NumberScrubber.tsx`) | 元素 `pointerdown`/输入事件、`document` 瞬态 `pointermove`/`pointerup` | 数值变更 `CustomEvent` | CAD 数值滑块输入框，支持鼠标左右拖拽连续微调参数 |
| **`Pane` / `PaneAxis` / `PaneResizeHandle`** (`pane/Pane.tsx`) | `PaneResizeHandle` `pointerdown` + `document` 瞬态 `pointermove`/`pointerup`；`Pane` 订阅父级 `PaneAxis.signals.flexScaleChanged` | `Pane.signals.flexScaleChanged`（自定义局部 Signal，通知子 `Viewport` 重算尺寸） | 可拖拽分屏布局系统，支持多视口/面板动态缩放 |
| **`Menu` & `MenuManager`** (`menu/Menu.tsx`, `MenuManager.ts`) | 触发器 `click`、`document` 外部点击关闭、`CustomEvent('closeMenu')` | 菜单展开/关闭 DOM 状态更新 | 弹出式下拉菜单与上下文菜单管理 |
| **`Toolbar` / `Palette`** (`toolbar/Toolbar.tsx`, `Palette.tsx`) | `signals.selectionChanged`、`selectionModeChanged`、按钮 `click` / `Palette` 过滤输入 | 派发命令 `CustomEvent` 或直接 `editor.enqueue(command)` | 底部/侧边工具栏与命令面板（按当前选择集动态展示上下文建模命令） |
| **`Planes` / `Snaps` / `UndoHistory`** | `constructionPlanesChanged` / `snapsEnabled`·`Disabled` / `historyAdded`·`historyChanged` | 点击触发施工平面切换、捕捉开关或跳回指定历史记录节点 | 右上角/侧边辅助状态面板 |

---

## 7. 六大核心端到端事件流动全流程

### 流程一：快捷键 / 右键 / 滚轮 / 原生菜单 → 命令启动与中断流

```mermaid
sequenceDiagram
    actor User as 用户
    participant OS as Electron 主进程菜单
    participant Win as window / KeyboardEventManager
    participant KM as KeymapManager
    participant CR as CommandRegistry
    participant CE as CommandExecutor
    participant Body as document.body & EditorSignals

    alt 路径 A：键盘快捷键 / 右键短按 / 滚轮
        User->>Win: keydown / pointerdown+up(<200ms) / wheel(capture)
        Win->>Win: 覆写 target=lastTarget 或合成 mouse2 / wheel+up
        Win->>KM: handleKeyboardEvent(syntheticEvent)
        KM->>CR: target.dispatchEvent(CustomEvent("command:center-box", bubbles))
    else 路径 B：Electron 原生菜单
        User->>OS: 点击菜单项
        OS->>Body: ipcRenderer.on('menu-command')
        Body->>CR: activeViewport.dispatchEvent(CustomEvent(cmdName, bubbles))
    end

    CR->>CR: window 捕获 → 从 target 向上冒泡 + CSS 特异性排序
    CR->>CE: 调用命令回调 → editor.enqueue(new CenterBoxCommand())
    CE->>CE: 若已有活跃命令，先调用 active.cancel()
    CE->>Body: body.setAttribute("command", "center-box")
    CE->>CR: 在 'crane3d-viewport' 瞬态注册 command:finish / command:abort
    CE->>Body: signals.commandStarted.dispatch(command)
    Note over CE,Body: 命令进入交互等待（PointPicker / Gizmo / Dialog）
```

**关键设计点**：无论输入来自键盘、鼠标右键短按、滚轮、TitleBar DOM 菜单还是 Electron 原生菜单，最终都会收敛为标准的 **DOM `CustomEvent` → `CommandRegistry`** 单一入口，保证了快捷键上下文与命令冲突处理的一致性。

---

### 流程二：视口悬停、点击与框选 → 仲裁 → 选择集 → 高亮渲染流

```mermaid
sequenceDiagram
    actor User as 用户
    participant Canvas as renderer.domElement
    participant MUX as ViewportControlMultiplexer
    participant SelCtrl as ViewportSelector
    participant SelDB as SelectionDatabase
    participant RSB as RenderedSceneBuilder
    participant VP as Viewport (Three.js)

    User->>Canvas: pointermove (悬停)
    Canvas->>MUX: onHover(event)
    MUX->>SelCtrl: 射线拾取 (Raycaster)
    SelCtrl->>SelDB: hover(intersection)
    SelDB->>RSB: signals.objectHovered / hoverDelta
    RSB->>VP: 更新悬停高亮材质 / OutlinePass 目标集合

    User->>Canvas: pointerdown (button === 0)
    Canvas->>MUX: startClick() 竞选 winner = ViewportSelector
    MUX->>VP: dispatchEvent('start') → 禁用 OrbitControls
    User->>Canvas: pointerup (单击或框选释放)
    SelCtrl->>SelDB: ChangeSelectionExecutor 更新选择集
    SelDB->>RSB: signals.objectSelected / selectionDelta / selectionChanged
    RSB->>VP: 更新选中高亮材质与边缘线缓冲
    SelDB-->>VP: Outliner 同步展开并高亮对应树节点
    MUX->>VP: dispatchEvent('end') → 恢复 OrbitControls
```

---

### 流程三：交互建模命令（Gizmo 拖拽 / PointPicker 捕捉）→ 异步几何计算 → 预览刷新流

```mermaid
sequenceDiagram
    actor User as 用户
    participant Doc as document (瞬态监听)
    participant Gizmo as AbstractGizmo / PointPicker
    participant VP as Viewport
    participant Fac as GeometryFactory
    participant Kernel as SMLib 内核
    participant GeoDB as GeometryDatabase
    participant Dialog as Dialog UI

    User->>Gizmo: pointerdown 命中 Gizmo 手柄
    Gizmo->>VP: dispatchEvent('start') → viewport.disableControls()
    Gizmo->>Doc: 挂载 document pointermove / pointerup

    loop 拖拽过程（高频）
        User->>Doc: pointermove
        Doc->>Gizmo: 投影计算 3D 增量 / SnapManager 捕捉
        Gizmo->>VP: signals.gizmoChanged / signals.snapped
        Gizmo->>Fac: 更新参数并调用 factory.update()
        Fac->>Kernel: 执行几何构造与三角化网格生成
        alt 计算成功
            Kernel-->>Fac: 返回临时拓扑与网格
            Fac->>GeoDB: addTemporaryItem() → signals.temporaryObjectAdded
            Fac->>Dialog: signals.factoryUpdated (清除红框告警)
            GeoDB->>VP: 下一帧渲染最新预览模型
        else 参数非法/内核失败
            Fac->>Dialog: signals.factoryUpdateFailed (显示告警样式)
        end
    end

    User->>Doc: pointerup / 右键 mouse2 (command:finish)
    Gizmo->>Doc: CompositeDisposable 移除瞬态监听
    Gizmo->>VP: dispatchEvent('end') → 恢复控制器
    Fac->>GeoDB: commit() → 移除临时对象，派发 objectAdded + factoryCommitted
```

---

### 流程四：视口轨道导航（Orbit / Pan / Zoom）与多控制器互斥流

```mermaid
sequenceDiagram
    actor User as 用户
    participant Canvas as renderer.domElement
    participant KEM as KeyboardEventManager
    participant MUX as ViewportControlMultiplexer
    participant Orb as OrbitControls
    participant VP as Viewport
    participant Ed as Editor

    alt 中键/右键拖拽导航
        User->>Canvas: pointerdown (中键/右键)
        Canvas->>Orb: 开始轨道旋转/平移
        Orb->>VP: dispatchEvent('start')
        VP->>VP: disableControls(navigationControls) 锁死选点/选择/Gizmo
        VP->>Ed: signals.viewportActivated.dispatch(viewport)
        loop 拖拽中
            Orb->>VP: dispatchEvent('change') → 更新相机与辅助网格
        end
        User->>Canvas: pointerup
        Orb->>VP: dispatchEvent('end') → enableControls()
    else 左键空白处拖拽回退
        User->>Canvas: pointerdown (button === 0)
        Canvas->>MUX: winner.startDrag() 返回 false
        MUX->>Orb: 主动移交 navigationControls.onPointerDown(e)
    else 滚轮缩放 vs 命令截断
        User->>KEM: wheel (window capture)
        alt 当前命令消费 wheel+up/down
            KEM->>KEM: stopPropagation() 截断，OrbitControls 不响应
        else 无命令消费
            KEM->>Orb: 正常传递至 OrbitControls 缩放相机
        end
    end
```

---

### 流程五：UI 窗口 / 面板双向同步流

1. **Outliner ↔ 3D 视口**：
   - **视口 → Outliner**：视口选中对象 → `SelectionDatabase` 派发 `selectionDelta` → `OutlinerElement.onSelectionDelta` 向上回溯 `scene.parent()` 自动展开所有祖先分组 → 重新渲染树列表。
   - **Outliner → 视口**：点击树节点 → `OutlinerItems` 派发冒泡 `CustomEvent('select'/'hover')` → `Outliner` 调用 `BasicOutlinerSelector`（或命令推入的 `temporary` 选择器）→ `SelectionDatabase` 派发信号 → `RenderedSceneBuilder` 高亮 3D 模型。
2. **Dialog / NumberScrubber ↔ GeometryFactory**：
   - 用户拖动 `NumberScrubber` → `document` 瞬态 `pointermove` 连续修改数值并派发自定义事件 → `AbstractDialog` 更新工厂参数并触发 `factory.update()` → 成功/失败分别通过 `factoryUpdated` / `factoryUpdateFailed` 反向驱动 `Dialog` 边框状态。
3. **Pane 分屏拖拽 → Viewport 自适应**：
   - 拖动 `crane3d-pane-resize-handle` → 计算左右/上下 `flexGrow` → 触发 `Pane.signals.flexScaleChanged` → 挂载在该 `Pane` 内的 `Viewport` 收到信号后同步调整 WebGLRenderer 与相机视口尺寸（无需等待 `window.resize`）。
4. **TitleBar ↔ Editor / Main Process**：
   - 点击文件/设置菜单 → 冒泡 `CustomEvent(data-command)` 走 `CommandRegistry`；点击最小化/最大化/关闭 → `ipcRenderer.send('window-event', ...)`；文档保存状态变化 → `Editor` 派发 `documentChanged` → `TitleBar` 刷新文件名与未保存指示点。

---

### 流程六：撤销 / 重做、历史快照与自动备份流

```mermaid
sequenceDiagram
    actor User as 用户
    participant CR as CommandRegistry
    participant Ed as Editor
    participant Hist as History
    participant Bkp as Backup
    participant UI as Outliner / UndoHistory / TitleBar
    participant VP as RenderedSceneBuilder & Viewport

    Note over Ed,Hist: 写入路径（建模命令提交后）
    Ed->>Hist: history.add(name, memento)
    Hist->>Bkp: signals.historyAdded → 触发节流自动备份落盘
    Hist->>UI: UndoHistory 刷新栈列表；Editor 标记 isDirty → documentChanged → TitleBar

    Note over User,VP: 恢复路径（Ctrl+Z / edit:undo）
    User->>CR: Ctrl+Z → CustomEvent("edit:undo")
    CR->>Ed: 执行 edit:undo 回调
    Ed->>Hist: history.undo()
    Hist->>Hist: 从 Memento 恢复 GeometryDatabase / Scene / SelectionDatabase
    Hist->>UI: signals.historyChanged → Outliner & UndoHistory 全量重绘
    Hist->>VP: signals.historyChanged → RenderedSceneBuilder 重建高亮，Viewport 刷新渲染
```

---

## 8. 焦点管理机制深度调研（Dialog / 键盘 / 鼠标分发变化）

### 8.1 总体结论：无集中式 FocusManager，采用“反焦点（Hover-First）+ 局部防御式拦截”

经全库检索，Crane3D **没有**传统桌面 GUI 框架（如 Qt/WPF）或 Web 模态组件库中的集中式“焦点管理器（FocusManager）”或焦点陷阱（Focus Trap）：

- 全库 `src/` 中 **`document.activeElement` 出现次数为 0**。
- 主动调用 `.focus()` 仅有 **2 处真实 DOM 聚焦**（`NumberScrubber.tsx:260` 数值编辑输入框、`OutlinerItems.tsx:150` 节点重命名输入框；其余 `Viewport.tsx` 中的 `focus()` 是相机对焦到选中物体，并非 DOM 焦点）。
- 主动调用 `.blur()` 仅有 **2 处**（`NumberScrubber.tsx:99` 回车确认后失焦、`OutlinerItems.tsx:156` 重命名回车后失焦）。

相反，Crane3D 采用了一套更贴合 3D CAD 习惯的**四维协同机制**来替代传统焦点管理：

1. **鼠标悬停路由（Hover-First）**：`KeyboardEventManager` 在 `window` 上通过 `pointermove` 持续记录 `lastTarget`，并在 `keydown`/`keyup` 时覆写 `event.target = lastTarget`，使快捷键上下文跟随鼠标所在区域（视口或面板），而非跟随 DOM 焦点。
2. **`tabIndex={-1}` 抑制非输入控件抢焦点**：所有非文本输入按钮显式移出焦点环，防止点击按钮后按空格/回车误触发按钮。
3. **CSS 状态属性上下文切换**：命令与交互工具通过 `document.body` 属性（`body[command='...']`、`body[gizmo='...']`）动态改变热键匹配作用域，而不依赖 DOM 焦点转移。
4. **文本编辑态局部 `stopPropagation()` + `PointerLock` 隔离**：只有在用户真正进入文本输入或数值拖拽时，才在局部控件内截断事件冒泡或锁定指针。

---

### 8.2 命令参数对话框（Dialog）弹出后，键盘与鼠标消息的分发变化

当交互命令执行 `dialog.execute(cb)` 时，`AbstractDialog` 仅派发 `signals.dialogAdded`，`Dialog.tsx` 收到后将悬浮表单挂载到 `<crane3d-dialog>` 中：

- **非模态且不抢焦点**：Dialog 弹出时**不会**自动调用 `.focus()`，也**不会**遮罩或阻断 3D 视口。用户可以在不关闭对话框的情况下直接旋转视角、拖拽 3D Gizmo 或切换捕捉。
- **`OK` / `Cancel` 按钮禁焦**：`Dialog.tsx:45-46` 中 `Cancel` 与 `OK` 按钮均设置了 `tabIndex={-1}`（同样见于 `TitleBar.tsx:88,120,123,126` 的工具栏与窗口按钮），确保点击后焦点不会滞留在按钮上。

Dialog 弹出后，消息分发会随**鼠标悬停位置**与**是否处于输入态**发生显著变化：

```mermaid
flowchart TB
    Start["命令参数 Dialog 已弹出 (body[command='...'])"]
    Start --> MPos{"鼠标指针位置 & 交互状态"}

    MPos -- "情况 A：鼠标悬停在 3D 视口上" --> V_Hover["lastTarget ∈ crane3d-viewport"]
    V_Hover --> V_Mouse["鼠标点击/拖拽：正常走 ViewportControlMultiplexer / OrbitControls / Gizmo"]
    V_Hover --> V_Key["键盘按下：冒泡至 window → KeyboardEventManager 覆写 target=lastTarget → 命中 body[command] crane3d-viewport 热键 (Enter/Esc/Gizmo 快捷键)"]

    MPos -- "情况 B：鼠标悬停在 Dialog 空白/标签上" --> D_Hover["lastTarget ∈ crane3d-dialog"]
    D_Hover --> D_Key["键盘按下：target=lastTarget 不在 crane3d-viewport 内 → 视口级命令热键 (含 Enter/Esc) 不触发！仅命中 body 级规则"]

    MPos -- "情况 C：点击/拖拽 NumberScrubber" --> NS_Down["onPointerDown: stopPropagation() + preventDefault() 阻止立即聚焦"]
    NS_Down -- "拖动 >= 200ms 或 >= 4px" --> NS_Drag["requestPointerLock() 锁定鼠标无限拖拽 → 松手 exitPointerLock()"]
    NS_Down -- "短按松开 (或 Tab 聚焦)" --> NS_Edit["渲染 input[type=text] → ref 自动 focus()+select()"]
    NS_Edit --> NS_Key["onKeyDown: e.stopPropagation() 阻断冒泡到 window，避免触发 CAD 快捷键"]
    NS_Key -- "Enter / onBlur" --> NS_Blur["派发 ChangeEvent → e.target.blur() 退出编辑态"]
```

#### 各场景下的具体机制拆解

| 场景 / 控件 | 源码位置 | 焦点与事件拦截动作 | 实际效果 |
| :--- | :--- | :--- | :--- |
| **Dialog 容器与按钮** | `Dialog.tsx:45-46`、`AbstractDialog.ts:61-73` | 按钮设 `tabIndex={-1}`；不主动 `focus()` | 保持非模态交互，不打断 3D 视口 Gizmo 操作 |
| **`NumberScrubber` 展示态** | `NumberScrubber.tsx:164-167, 253` | 展示 `<div>` 设 `tabIndex={0}` + `onFocus` 切入编辑态；`onPointerDown` 调用 `stopPropagation()` + `preventDefault()` | 支持用 `Tab` 键在对话框多个数值字段间顺序切换；同时防止鼠标按住准备拖拽时就误触发聚焦 |
| **`NumberScrubber` 拖拽态** | `NumberScrubber.tsx:128-131, 208` | 超过 `200ms` 或 `4px` 后调用 `this.requestPointerLock()`，松手后 `document.exitPointerLock()` | 鼠标指针被浏览器锁定，实现不受屏幕边界限制的无限滑动微调 |
| **`NumberScrubber` 编辑态** | `NumberScrubber.tsx:99, 260` | 挂载 `<input>` 时 `ref={i => { i?.focus(); i?.select() }}`；绑定 `onKeyDown={e => e.stopPropagation()}`；提交后 `e.target.blur()` | 键盘数字/退格键仅作用于输入框，不冒泡到 `window` 触发 `x`/`delete`/`g` 等建模快捷键 |
| **`OutlinerItems` 重命名** | `OutlinerItems.tsx:146-164` | 双击调用 `input.select(); input.focus()`；`handleEnter` 中 `e.stopPropagation()`，回车后 `blur()` | 重命名期间隔离键盘事件，避免退格键误删场景物体 |
| **`MenuManager` 下拉菜单** | `MenuManager.ts:93-103` | 展开时在 `document` **捕获阶段（`useCapture = true`）**挂载 `pointerdown`（点外关闭）与 `keydown`（`Escape` 关闭） | 优先级高于冒泡阶段，保证下拉菜单展开时 `Esc` 先关闭菜单 |
| **`PointPicker` 选点阶段** | `PointPicker.ts:215-255`、`default-keymap.ts:353` | 在 `document` 上监听 `keydown`/`keyup`（`Shift` 锁定捕捉）；`body[gizmo=point-picker]` 在全局 `body` 级绑定 `n/b/t/x/y/z/s/enter/mouse2` | 选点期无需鼠标停在特定子元素，全局可直接按轴向约束与确认键 |

---

### 8.3 逻辑焦点：`Editor.activeViewport` 的主动管理

虽然没有 DOM 焦点管理器，但在多视口分屏场景下，`Editor` 维护了**逻辑活动视口（`activeViewport`）**作为全局操作的默认目标：

- **更新时机**：`Viewport` 在 `OrbitControls` 触发 `start` 或交互激活时派发 `signals.viewportActivated.dispatch(this)`，`Editor.ts:130-134` 接收后更新 `_activeViewport`（若尚未激活过，默认回退到首个视口 `[...this.viewports][0]`）。
- **核心消费点**：
  - `Editor.ts:300`：Electron 主进程下发的 `menu-command` IPC 会派发到 `activeViewport?.domElement ?? document.body`。
  - `AbstractGizmo.ts:189` / `CompositeGizmo.ts:84`：Gizmo 派发的命令事件定向发送到 `activeViewport.renderer.domElement`。
  - 施工平面切换（`Planes.tsx:52`）与文件导入/绘制命令（`CutCommand`、`CurveCommand`、`RectangleCommand`）均读取 `activeViewport.constructionPlane`。

---

### 8.4 调研发现的现有焦点边界隐患

基于上述代码实现，当前无中心化焦点管理的设计存在 **3 个值得关注的边界问题**：

1. **鼠标悬停在 Dialog 上时 `Enter` / `Esc` 失效**：
   - `default-keymap.ts:374-380` 将 `escape → command:abort` 和 `enter → command:finish` 绑定在 `body[command] crane3d-viewport` 下，而不是 `body[command]` 下。
   - 当用户刚调完 Dialog 参数、鼠标仍停留在 Dialog 区域（且已离开输入框）时，`lastTarget` 位于 `<crane3d-dialog>` 内，此时按 `Enter` 确认或 `Esc` 取消命令不会匹配 `crane3d-viewport`，必须把鼠标移回 3D 画布或点击 OK/Cancel 按钮。
2. **输入控件仅拦截了 `keydown`，未拦截 `keyup`**：
   - `NumberScrubber.tsx:260` 和 `OutlinerItems.tsx:56` 只在 `<input>` 上对 `onKeyDown` 调用了 `e.stopPropagation()`，未对 `onKeyUp` 阻断冒泡。
   - 由于 `KeyboardEventManager` 同时监听 `window` 的 `keydown` 与 `keyup`，若用户在输入框内按键（尤其是 `Tab`、`Alt`、`Ctrl` 等绑定了松开事件 `^tab` / `^alt` / `^ctrl` 的键），松手时的 `keyup` 仍会冒泡到 `window` 并按 `lastTarget` 触发对应松开命令。
3. **DOM 焦点与 `lastTarget` 分离时的串扰风险**：
   - 若未来新增表单控件（如普通 `<input type="text">`、`<textarea>` 或搜索框）时忘记加 `onKeyDown={e => e.stopPropagation()}`，一旦用户在聚焦输入期间把鼠标移到了 3D 视口上，`KeyboardEventManager.onKey` 会把该键盘事件的 `target` 覆写为视口，导致打字同时误触发建模快捷键。
   - **改进建议**：可在 `KeyboardEventManager.onKey` 入口增加一层统一的 `document.activeElement` 守卫（例如当 `activeElement` 为 `INPUT` / `TEXTAREA` / `SELECT` / `isContentEditable` 时直接跳过 `KeymapManager`，除非显式放行特定组合键），从源头彻底消除输入态与快捷键的冲突。

---

## 9. 架构设计亮点与工程注意事项

### 核心亮点
1. **Hover-First 的专业 CAD 交互体验**：`KeyboardEventManager` 通过 `lastTarget` 覆写和右键短按/滚轮事件合成，解决了传统 Web 应用“必须先点中焦点才能用快捷键”以及“滚轮/右键与 3D 导航冲突”的痛点。
2. **统一命令入口**：键盘、鼠标右键、滚轮、HTML 标题栏菜单和 Electron 原生菜单全部归口为 `CustomEvent` + `CommandRegistry`，任何命令只需注册一次即可被所有入口复用，并天然支持基于 DOM 树和 `body[command]` 的上下文覆盖。
3. **严格的控制器互斥与降级回退**：`ViewportControlMultiplexer` 的 `only()` 独占机制、`disableControls()` 锁以及 `startDrag() === false` 回退轨道导航的设计，保证了复杂交互态下不会出现“拖 Gizmo 时视角乱转”或“点空白处无法旋转”的问题。
4. **确定性的订阅销毁**：全面使用 `event-kit` 的 `CompositeDisposable` 管理 DOM 监听、命令注册与信号订阅，使高频启停的交互命令与瞬态拖拽监听具备清晰的生命周期边界。

### 工程注意点（后续演进与性能优化参考）
1. **高频信号触发与渲染解耦**：在 Gizmo 拖拽、选点移动与悬停过程中，`objectHovered`、`snapped`、`gizmoChanged`、`factoryUpdated` 均按指针事件频率同步派发；若未来引入更重的 UI 面板（如属性检查器），建议对非渲染类 UI 订阅做 `requestAnimationFrame` 合批或节流，避免高频 DOM 重绘拖慢 3D 交互帧率。
2. **临时对象与选择信号的 GPU 资源联动**：如 `docs/todo/threeissues.md` 中分析，高频 `hoverDelta` / `temporaryObjectAdded` 驱动的渲染更新需要确保复用缓冲与延迟释放，避免在事件回调热路径中同步触发昂贵的 WebGL 资源销毁。
3. **全局 `EditorSignals` 规模控制**：当前已有 62 个信号，部分细粒度信号（如 `objectHidden` / `groupChanged`）与粗粒度信号（`sceneGraphChanged`）并存；新增功能时应明确区分增量信号与全量刷新信号，防止单个操作触发 UI 多次重复渲染。
