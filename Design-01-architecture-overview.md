# 01. 系统总览与整体架构 (Architecture Overview)

> 核心源码：`src/index.ts`, `src/Menu.ts`, `src/renderer.ts`, `src/editor/Editor.ts`, `src/editor/GeometryDatabase.ts`, `src/components/viewport/Viewport.tsx`

## 1. 项目定位与技术选型

**Crane3D** 是一款面向工业设计与硬表面建模的开源 NURBS / B-Rep 桌面 CAD 软件（LGPL-3.0），核心设计理念是**以艺术家友好的直接建模交互驱动开源 C++ 实体几何内核 SMLib**。

| 架构层次 | 核心技术 | 职责边界 |
| :--- | :--- | :--- |
| **运行与构建层** | Node.js `26.15.0` LTS + Yarn `4.19.0` + Electron Forge `8.0.1` | 依赖锁定、CMake 原生插件构建、Webpack 5 双端打包与跨平台分发 |
| **桌面宿主层** | Electron `45.7.0` + `@electron/remote` | 原生窗口管理（无边框自定义标题栏与防白屏启动）、原生菜单 (`Menu.ts`)、文件对话框、按会话诊断与崩溃恢复 |
| **几何内核层** | 开源 SMLib (`external/usd-brep`) + C++17 N-API (`build/Release/smlib.node`) | 精确 NURBS 曲线/曲面、B-Rep 实体布尔、圆角/倒角、放样/扫掠、直接建模、自适应网格细分、`.smb` 序列化与原生崩溃黑匣子 |
| **状态与模型层** | TypeScript `6.0.3` (`moduleResolution: "bundler"`) + `signals` | `Editor` 中央协调器、`GeometryDatabase`、`Scene`、`SelectionDatabase`、Memento `History` 撤销栈 |
| **交互与命令层** | `CancellablePromise` 协程 + `GeometryFactory` | 多步骤拾取状态机、实时非破坏性预览、亚公差与内核错误韧性保护、3D Gizmo 操纵器 |
| **三维渲染层** | Three.js `0.187.0` (`WebGLRenderer`) | `VisualModel` 拓扑代理、纯 Three.js 屏幕容差射线与框选、sRGB `ColorManagement`、`OutputPass`、MatCap/HDRI 材质与轮廓描边后处理 |
| **界面与快捷键层** | Preact `10` Web Components (`<crane3d-*>`) + Tailwind CSS + `atom-keymap-crane3d` | 全画幅 3D 视口 + 悬浮 HUD 面板、动态上下文工具栏、CSS 选择器级快捷键映射 |

## 2. Electron 双进程模型与启动时序

```mermaid
graph TD
    subgraph "Main Process (主进程)"
        main["Main Process (src/index.ts)"]
        menu["Menu System (src/Menu.ts)"]
        diagMain["DiagnosticsManager & SessionLogger"]
        dialog["File Dialogs & IPC"]
    end

    subgraph "Renderer Process (渲染进程)"
        renderer["Renderer (src/renderer.ts)"]
        kernel["SMLib Kernel (build/Release/smlib.node)"]
        diagMon["DiagnosticsMonitor"]
        editor["Editor (src/editor/Editor.ts)"]
        ui["HUD Web Components (crane3d-*)"]
    end

    main --> |"creates"| renderer
    main --> |"manages"| menu
    main --> |"initializes"| diagMain
    main --> |"provides"| dialog
    renderer --> |"init"| kernel
    renderer --> |"monitors"| diagMon
    renderer --> |"initializes"| editor
    renderer --> |"registers"| ui
    renderer --> |"startup stage / log IPC"| diagMain
    editor <--> ui
    editor --> |"IKernel"| kernel
```

### 2.1 主进程 (`src/index.ts`, 入口 `.webpack/main/index.cjs`)
1. 初始化 `DiagnosticsManager` 与当前会话目录（`session.json` / `main.log` / `renderer.log` / `native-crash.log`）、`crashReporter` 与 `@electron/remote/main`。
2. 创建无边框主窗口（配合自定义 `<crane3d-titlebar>`）：使用深色不透明背景 `#191919`，将 `electron-window-state.manage()` 延迟至 `ready-to-show` / `did-finish-load` 避免启动白屏；从 `package.json` 动态派生窗口标题（`productName + version`）；开发模式下对 dev-server `did-fail-load` 竞争进行自动重试。
3. 监听渲染进程同步上报的启动阶段（`renderer-start` -> `kernel-init-done` -> `editor-init-done` -> `backup-load-loaded`）及 `render-process-gone` 事件，以十六进制格式化退出码（如 `0xC0000005`）；若崩溃发生在备份恢复阶段则自动安全重载一次并跳过损坏备份。
4. 通过 `buildMenu(mainWindow)` (`src/Menu.ts`) 注册原生菜单（含 `Default` / `Blender` / `Maya` / `Moi3D` / `3ds Max` / `Touchpad` 导航预设，以及 `Help` 菜单下的 `Export Diagnostic Report...`、`Open Logs Folder`、`Emergency clear backup`）。

### 2.2 渲染进程装配 (`src/renderer.ts`)
1. 优先导入 `index.css` 避免首帧无样式闪烁；接入会话日志转发与启动阶段上报。
2. 调用 `getKernel().lifecycle.init()` 初始化 SMLib 原生内核，并注册 `native-crash.log` 会话路径与崩溃信号/DbgHelp 处理器。
3. 通过 `ConfigFiles` 加载 `~/.crane3d/` 下的用户主题（`theme.json`）、快捷键（`keymap.json`）与偏好配置（`settings.json`）。
4. 实例化中央协调器 `Editor` 与 `DiagnosticsMonitor`（周期采样 RSS / ArrayBuffers / `HandleTable` 计数），装配全部核心与支撑子系统。
5. 注册全部几何建模命令与默认快捷键；文件拖拽打开已迁移至 Electron 45 `webUtils.getPathForFile()`。
6. 按依赖顺序注册全部 `<crane3d-*>` 自定义元素（`TitleBar`、`Viewport`、`Palette`、`ViewportHeader`、`Outliner`、`Dialog`、`Toolbar`、`Snaps`、`Planes`、`Keybindings`、`Menu` 等），最后加载自动备份。

## 3. 核心子系统依赖架构

```mermaid
graph TD
    subgraph "Core Systems (核心系统)"
        Editor["Editor"]
        GeometryDB["GeometryDatabase"]
        Scene["Scene"]
        SelectionDB["SelectionDatabase"]
        History["History"]
        EditorSignals["EditorSignals"]
        CommandExecutor["CommandExecutor"]
    end

    subgraph "Support Systems (支撑系统)"
        Materials["MaterialDatabase"]
        Snaps["SnapManager"]
        Layers["LayerManager"]
        Planes["PlaneDatabase"]
        Visual["RenderedSceneBuilder"]
        Diagnostics["DiagnosticsMonitor"]
    end

    Editor --> GeometryDB
    Editor --> Scene
    Editor --> SelectionDB
    Editor --> History
    Editor --> EditorSignals
    Editor --> CommandExecutor
    Editor --> Materials
    Editor --> Snaps
    Editor --> Layers
    Editor --> Planes
    Editor --> Visual
    Editor --> Diagnostics

    GeometryDB --> |"IKernel / HandleRef"| SMLib["SMLib Kernel (smlib.node)"]
```

| 子系统 | 职责说明 |
| :--- | :--- |
| **`Editor`** | 中央枢纽，连接所有子系统，管理活跃视口、`currentFilePath`/`isDirty` 文档状态、进程内 `clear()` 新建文档与文件打开/保存入口 |
| **`GeometryDatabase`** | 维护 SMLib `HandleRef` 数学对象与 Three.js `VisualModel` 代理的双向映射及生命周期 |
| **`Scene`** | 管理对象层级树（`Groups`、`Nodes`、`Empties`）、可见性、可选性与材质分配 |
| **`SelectionDatabase`** | 维护 `selected` 与 `hovered` 的 8 类拓扑集合及选择模式（`SelectionModeSet`） |
| **`History`** | 基于 Memento 模式实现多子系统协同的 Undo/Redo 撤销栈 |
| **`EditorSignals`** | 强类型信号事件总线，驱动视口重绘、大纲刷新、标题栏文档状态同步与面板更新 |
| **`CommandExecutor`** | 调度建模与选择命令的入队、中断、取消与历史快照提交 |
| **`DiagnosticsMonitor`** | 定时采集进程内存、原生句柄数与渲染资源计数，写入当前会话日志并在导出诊断报告时汇总 |

## 4. 单向闭环建模数据流

```text
[用户输入: 快捷键 / HUD 按钮 / 拖拽 3D Gizmo]
        │
        ▼
[CommandExecutor] ──► 启动 Command 协程 (CancellablePromise)
        │
        ├──► [ViewportSelector / PointPicker] ──► 借助 SnapManager & GeometryPicker 拾取拓扑/点
        │
        ▼
[GeometryFactory] ──► 亚公差校验 & 实时参数变更 ──► 通过 IKernel / KernelExecutionQueue 调用 SMLib (smlib.node)
        │
        ▼
[GeometryDatabase (临时/幻影预览)] ──► [CachedSerialMeshCreator] ──► [RenderedSceneBuilder] ──► Three.js 视口实时预览
        │
        ▼ (用户确认提交)
[GeometryDatabase.commit()] ──► 写入正式 HandleRef + [History.add(Memento)] ──► 派发 EditorSignals 刷新 UI 与脏标记
```
