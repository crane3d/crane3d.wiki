# Crane3D 架构与设计文档索引

本目录归档 **Crane3D**（`crane3d/crane3d`）当前的系统架构与核心子系统设计，基于 **Node.js 26.15 LTS + Yarn 4.19.0 + Electron 45 + TypeScript 6.0 + Preact 10 + Three.js 0.187.0 + 开源 SMLib C++ 内核 (`external/usd-brep`)** 与**全画幅悬浮 HUD 界面架构**整理。

> 代码改动与本目录文档的联动刷新规范详见 [`docs/AGENTS.md`](https://github.com/crane3d/crane3d/blob/master/docs/AGENTS.md)。

## 文档目录

| 编号 | 文档文件 | 核心主题与源码映射 |
| :--- | :--- | :--- |
| **01** | [01-architecture-overview.md](Design-01-architecture-overview) | 系统总览与整体架构：Electron 45 + TypeScript 6.0 双进程模型、防白屏启动装配与阶段诊断、动态版本标题栏、核心子系统依赖图与单向建模数据流（`src/index.ts`, `src/renderer.ts`, `src/editor/Editor.ts`） |
| **02** | [02-smlib-kernel-architecture.md](Design-02-smlib-kernel-architecture) | SMLib 几何内核与 N-API 绑定架构：`external/usd-brep`、`backends/smlib/` 世代句柄表、3 层拓扑追踪、N-API 异常与缓冲边界加固、重构网格化策略、414 项 C++ 断言与 2D DCEL 区域提取（`backends/smlib/`, `src/kernel/`） |
| **03** | [03-editor-database-and-history.md](Design-03-editor-database-and-history) | 核心编辑器、几何数据库、场景层级与持久化：`Editor`/`EditorSignals`、进程内 `New Document` 清理、`GeometryDatabase`、`Scene`/`Groups`/`Nodes`、Memento 撤销栈、`.crane` v2 序列化与 `.loading.lock` 崩溃备份隔离（`src/editor/`） |
| **04** | [04-viewport-and-rendering.md](Design-04-viewport-and-rendering) | 视口系统、可视化模型与 Three.js 渲染管线：`<crane3d-viewport>` 三层场景、`EffectComposer` 7 通道后处理、`CachedSerialMeshCreator` (LRU-512)、自适应容差/面变法线/水密边界网格化、`SolidLOD`、5 种材质模式与纯 Three.js 屏幕容差射线检测（`src/components/viewport/`, `src/visual_model/`） |
| **05** | [05-selection-and-snapping.md](Design-05-selection-and-snapping) | 拓扑选择系统与三维几何捕捉：8 类 `TypedSelection`、`SelectionModeSet` 与 `LayerManager`（含 X-Ray）联动、点击/钻取/框选策略、基于 SMLib 解析曲线与 Frenet 导数的特征/衍生捕捉（`src/selection/`, `src/editor/snaps/`） |
| **06** | [06-command-system-and-modeling.md](Design-06-command-system-and-modeling) | 命令系统、建模算子与 3D Gizmo 交互：`CancellablePromise` 协程、`Command`/`GeometryFactory` 状态机、24 工厂交互拖拽错误韧性与亚公差保护、`src/commands/` 零 Three.js 几何约束与三轴组合 Gizmo（`src/command/`, `src/commands/`） |
| **07** | [07-gui-layout-and-keybindings.md](Design-07-gui-layout-and-keybindings) | GUI 布局架构、Web Components 界面与快捷键引擎：全画幅 3D 视口 + 悬浮 HUD 分层布局、实色 `TitleBar` 与点击型下拉菜单、动态版本/文件名同步、`Help` 诊断菜单入口与 `atom-keymap-crane3d`（`src/index.html`, `src/css/index.css`, `src/components/`, `src/startup/`） |
| **08** | [08-build-testing-and-ci.md](Design-08-build-testing-and-ci) | 构建、测试、打包与 CI 工程规范：Node 26.15 LTS + Yarn 4.19.0 + Electron 45 + Forge 8 + TypeScript 6.0 + Jest 30 + ESLint 10、`ensure-smlib.cjs` 源码变动自动重编、119 个全量自动发现 Jest CI 套件、本地 ASan/泄漏体检与 GitHub Wiki 自动同步（`package.json`, `forge.config.js`, `jest.ci.config.ts`, `.github/workflows/`） |
| **09** | [09-diagnostics-logging-and-crash-reporting.md](Design-09-diagnostics-logging-and-crash-reporting) | 跨平台诊断、统一日志、原生崩溃捕获与本地检查工具：按会话存储隔离、分级同步/异步日志、Windows DbgHelp / POSIX 信号捕获、64 槽 N-API 黑匣子、内存/句柄/GPU 泄漏监控与本地 ASan/压测工具链（`src/diagnostics/`, `backends/smlib/src/crash_diagnostics.*`, `tools/check-*.cjs`） |
