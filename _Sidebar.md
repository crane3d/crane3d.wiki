### 快速开始
* [首页 (Home)](Home)

### 架构与设计
* [架构设计总览](Design-Index)
  * [01. 系统总览与整体架构 (Architecture Overview)](Design-01-architecture-overview)
  * [02. SMLib 几何内核与 N-API 绑定架构](Design-02-smlib-kernel-architecture)
  * [03. 核心编辑器、几何数据库、场景层级与持久化](Design-03-editor-database-and-history)
  * [04. 视口系统、可视化模型与 Three.js 渲染管线](Design-04-viewport-and-rendering)
  * [05. 拓扑选择系统与三维几何捕捉 (Selection & Snapping)](Design-05-selection-and-snapping)
  * [06. 命令系统、建模算子与 3D Gizmo 交互](Design-06-command-system-and-modeling)
  * [07. GUI 布局架构、Web Components 界面与快捷键引擎](Design-07-gui-layout-and-keybindings)
  * [08. 构建、测试、打包与 CI 工程规范](Design-08-build-testing-and-ci)
  * [09. 跨平台诊断、统一日志、原生崩溃捕获与本地检查工具](Design-09-diagnostics-logging-and-crash-reporting)

### 功能指南
* [功能特性总览](Features-Index)
  * [1. 界面布局与三维视口](Features-01-interface-and-viewport)
  * [2. 选择系统与几何捕捉](Features-02-selection-and-snapping)
  * [3. 草图绘制、曲线编辑与自动面域](Features-03-sketching-and-curves)
  * [4. 实体建模、曲面与直接编辑](Features-04-solid-and-direct-modeling)
  * [5. 变换、自由模式、阵列与镜像](Features-05-transform-array-and-mirror)
  * [6. 场景管理、材质、文件格式与快捷键](Features-06-scene-materials-and-io)

### 命令参考
* [全部建模命令索引 (73)](Commands-Index)

### 技术方案
* [技术方案总览](Plans-Index)
  * [Crane3D 跨平台诊断、日志、崩溃捕获与本地内存检查技术方案及实施计划](Plan-diagnostic)
  * [Crane3D 全画幅视口与悬浮 GUI 布局重构设计方案](Plan-gui)
  * [more](Plan-more)
  * [C3D 替换为 SMLib（usd-brep）可执行工程规格与开发计划](Plan-smlib)
  * [全量几何命令、选项组合与 SMLib C++ 测试补全计划](Plan-tests)
  * [Three.js r140 → r187 升级技术分析与实施计划](Plan-threejs)

### 技术专题
* [技术专题总览](Topics-Index)
  * [Crane3D 全代码库数据类型调研（模块、生命周期与相互转换）](Topic-data)
  * [Crane3D 事件系统架构与全流程深度调研](Topic-event)
  * [Crane3D Three.js 可视化架构与数据全生命周期调研](Topic-visulizatoin)
  * [Crane3D 交互建模架构、典型命令剖析与全量命令盘点](Topic-交互建模)
