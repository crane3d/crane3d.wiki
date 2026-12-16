# Crane3D 当前版本特性总览

本目录对照 [Plasticity 官方文档](https://github.com/KioArts/plasticity-document-revisions) 的功能分类体系，结合当前 **Crane3D**（基于 **SMLib** C++ 几何内核与 **Electron 35 LTS** + **Three.js WebGL2**）的实际代码实现，系统梳理当前版本已支持的全部核心特性，并去除当前版本尚未实现的选项与模块。

## 特性文档目录

| 文档 | 主题 | 核心内容 |
| :--- | :--- | :--- |
| [01-interface-and-viewport.md](Features-01-interface-and-viewport) | 界面布局与三维视口 | 全画幅悬浮 HUD 界面、视口导航、正交/透视切换、X-Ray、MatCap 渲染模式、构造平面与网格 |
| [02-selection-and-snapping.md](Features-02-selection-and-snapping) | 选择系统与几何捕捉 | 控制点/边/面/面域/实体/参考图选择模式、选择转换、轴向与法向/切向三维捕捉 |
| [03-sketching-and-curves.md](Features-03-sketching-and-curves) | 草图绘制、曲线编辑与自动面域 | 直线、多类型样条曲线、基础草图图形、数学参数曲线、2D DCEL 自动面域与曲线编辑命令 |
| [04-solid-and-direct-modeling.md](Features-04-solid-and-direct-modeling) | 实体建模、曲面与直接编辑 | 基本体与实时布尔、拉伸/旋转/放样/扫掠/管道、布尔/切割、圆角/倒角、抽壳与直接面编辑 |
| [05-transform-array-and-mirror.md](Features-05-transform-array-and-mirror) | 变换、自由模式、阵列与镜像 | Move/Rotate/Scale 智能分发、Freestyle 点对点对齐、Place 贴合放置、环形/矩形阵列与镜像 |
| [06-scene-materials-and-io.md](Features-06-scene-materials-and-io) | 场景管理、材质、文件格式与快捷键 | Outliner 分组与可见性、PBR 材质、参考图、`.crane` v2 / `.smb` / `.obj` / `.stl` / STEP / IGES 导入导出 |

## 当前版本核心技术定位

- **自主 NURBS / B-Rep 几何内核**：采用原生 C++ N-API 插件承载的 **SMLib** 几何内核，支持精确解析与自由曲面实体建模、布尔运算、圆角/倒角、抽壳、偏移与直接面编辑。
- **面向对象上下文的直觉式工作流**：类似 Plasticity 的上下文智能分发机制——同一快捷键（如 `G` / `R` / `S` / `X` / `Shell`）会根据当前选中的是实体、面、曲线、控制点还是参考图自动路由至对应命令。
- **73 个内置建模与编辑命令**：完整命令说明与源码索引请参阅 [`docs/cmds/`](Commands-Index) 目录。

## 与 Plasticity 商业版文档的差异说明

为避免误导，本文档与 `docs/cmds/` 均已剔除当前 Crane3D 尚未包含的 Plasticity v1/v2 特性，包括但不限于：

- **软件桥接与分享**：Blender Live Link、Cinema 4D Bridge、Plasticity Share。
- **高阶曲面与约束模块**：XNurbs、Constrained Surface、Patch / Square / Match Face、二维草图约束系统（Constraint System）、径向菜单（Radial Menu）、剖面分析（Section Analysis）、曲率梳测量工具（Measure / Curvature Comb）。
- **关联实例与扩展格式**：关联实例（Instances / `Alt + D`）、Hidden Line / SVG 导出、Parasolid（`.x_t` / `.x_b`）、Rhino（`.3dm`）、FBX / glTF 导出。
