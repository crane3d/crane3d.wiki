# Crane3D 架构与设计文档索引

本目录归档 **Crane3D**（`crane3d/plasticity`）当前的系统架构与核心子系统设计，基于 **Electron 35 LTS + TypeScript 5.9 + Preact 10 + Three.js r140 + 开源 SMLib C++ 内核 (`external/usd-brep`)** 与**全画幅悬浮 HUD 界面架构**整理。

## 文档目录

| 编号 | 文档文件 | 核心主题与源码映射 |
| :--- | :--- | :--- |
| **01** | [01-architecture-overview.md](Design-01-architecture-overview) | 系统总览与整体架构：Electron 35 LTS 双进程模型、启动装配时序、核心子系统依赖图与单向建模数据流（`src/index.ts`, `src/renderer.ts`, `src/editor/Editor.ts`） |
| **02** | [02-smlib-kernel-architecture.md](Design-02-smlib-kernel-architecture) | SMLib 几何内核与 N-API 绑定架构：`external/usd-brep`、`backends/smlib/` 世代句柄表与拓扑追踪、`IKernel`/`HandleRef` 抽象层、V8 托管内存安全与 2D DCEL 区域提取（`backends/smlib/`, `src/kernel/`） |
| **03** | [03-editor-database-and-history.md](Design-03-editor-database-and-history) | 核心编辑器、几何数据库、场景层级与持久化：`Editor`/`EditorSignals`、`GeometryDatabase`（`HandleRef` 映射与临时/幻影对象）、`Scene`/`Groups`/`Nodes`、Memento 撤销栈与 `.crane` v2 序列化（`src/editor/`） |
| **04** | [04-viewport-and-rendering.md](Design-04-viewport-and-rendering) | 视口系统、可视化模型与 Three.js 渲染管线：`<crane3d-viewport>` 三层场景、`EffectComposer` 7 通道后处理、`CachedSerialMeshCreator` (LRU-512)、`SolidLOD`、5 种材质模式与屏幕容差射线检测（`src/components/viewport/`, `src/visual_model/`） |
| **05** | [05-selection-and-snapping.md](Design-05-selection-and-snapping) | 拓扑选择系统与三维几何捕捉：8 类 `TypedSelection`、`SelectionModeSet` 与 `LayerManager`（含 X-Ray）联动、点击/钻取/框选策略、基于 SMLib 的特征与衍生捕捉（`src/selection/`, `src/editor/snaps/`） |
| **06** | [06-command-system-and-modeling.md](Design-06-command-system-and-modeling) | 命令系统、建模算子与 3D Gizmo 交互：`CancellablePromise` 协程、`Command`/`GeometryFactory` 状态机、创建/布尔/拉伸/圆角/轮廓/面修改/镜像算子与三轴组合 Gizmo（`src/command/`, `src/commands/`） |
| **07** | [07-gui-layout-and-keybindings.md](Design-07-gui-layout-and-keybindings) | GUI 布局架构、Web Components 界面与快捷键引擎：全画幅 3D 视口 + 悬浮 HUD 分层布局、实色 `TitleBar` 与点击型下拉菜单、`Palette`/`Outliner`/`Snaps`/`Planes`/`Toolbar`/`Dialog` 避让机制与 `atom-keymap-crane3d`（`src/index.html`, `src/css/index.css`, `src/components/`, `src/startup/`） |
| **08** | [08-build-testing-and-ci.md](Design-08-build-testing-and-ci) | 构建、测试、打包与 CI 工程规范：Node 22 + Yarn 3.1.1、C++ SMLib CMake 构建、双端 Webpack 5 + Electron Forge 7、Jest CI 69 套件与 UI 回归测试同步规范（`package.json`, `forge.config.js`, `jest.ci.config.ts`, `.github/workflows/ci.yml`） |
| **09** | [09-diagnostics-logging-and-crash-reporting.md](Design-09-diagnostics-logging-and-crash-reporting) | 跨平台诊断、统一日志、原生崩溃捕获与本地检查工具：按会话存储隔离、分级同步/异步日志、Windows DbgHelp / POSIX 信号捕获、64 槽 N-API 黑匣子、内存/句柄/GPU 泄漏监控与本地 ASan/压测工具链（`src/diagnostics/`, `backends/smlib/src/crash_diagnostics.*`, `tools/check-*.cjs`） |
