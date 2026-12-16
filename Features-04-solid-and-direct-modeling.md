# 4. 实体建模、曲面与直接编辑

Crane3D 基于 **SMLib** B-Rep / NURBS 实体内核构建，支持从基础几何体、草图成型到布尔运算、倒圆抽壳与直接面编辑的完整三维 CAD 建模流程。

## 基本体与实时布尔成型

创建基本几何体时，若新几何体与场景中已有实体相交，系统会自动提供实时布尔预览，无需先创建再二次执行布尔：

- **长方体**：`CornerBoxCommand`（`Shift + C`）、`CenterBoxCommand`（`Shift + V`）、`ThreePointBoxCommand`，支持 `D`（宽）/ `F`（长）/ `H`（高）调节与 `BoxDialog` 精确输入。
- **圆柱体**：`CylinderCommand`（`Shift + X`），支持 `D`（高度）/ `F`（半径）调节与 `EditCylinderDialog` 精确输入。
- **球体**：`SphereCommand`（`Shift + Z`），支持圆心与半径快速创建。
- **实时布尔快捷键**：创建上述基本体（以及拉伸、管道）时，按 `Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）即可实时切换结果。

## 草图驱动成型（生成实体与曲面）

- **拉伸（`ExtrudeCommand`，`E`）**：支持闭合面域、实体面（含多面批量拉伸）及曲线拉伸；支持双向距离、正反拔模角（`A` / `S`）、薄壁厚度（`T`）、自由方向拉伸（`F`）及实时布尔。
- **旋转成型（`RevolutionCommand`）**：绕自定义两点轴线旋转截面，支持双向角度（`Side 1` / `Side 2`）、薄壁厚度及 `Sphere` / `Torus` 拓扑选项。
- **放样（`LoftCommand`，`L`）**：在两条或多条截面曲线间平滑过渡生成实体或曲面，支持拾取引导脊线（`Select spine`）、首尾闭合（`Closed`）与薄壁厚度（`T`）。
- **扫掠（`EvolutionCommand`，`Shift + P` / `Alt + E`）**：将截面面域或面沿路径曲线扫掠，支持 `Parallel` / `Preserve` / `Orthogonal` 三种截面姿态模式及薄壁厚度。
- **管道（`PipeCommand`，`P`）**：沿路径曲线生成圆形、正多边形（通过 `Vertex count` 控制边数）或自定义截面管道，支持壁厚（`T`）、扭转角（`A`）及实时布尔。

## 布尔运算与切割

- **实体布尔（`BooleanCommand`，`Q`）**：支持并集（`Q`）、差集（`W`）、交集（`E`）；预览期间内嵌平移 Gizmo 可实时微调工具体位置；支持共面合并、相切边合并与保留工具体（`Keep Tools`）。
- **切割实体（`CutCommand`，`C`）**：使用曲线、面或实体作为切割器将目标实体分割为多个独立实体，支持共面/相切边合并。

## 圆角、倒角、抽壳与片体延伸

- **圆角与倒角（`FilletSolidCommand`，`B`）**：对实体边创建对称或不对称圆角（`D`）及倒角（`C`），支持圆锥截面系数（`Conic`）、`Fillet` / `Span` 形态、三种拐角处理（`Pointed` / `Uniform` / `Sharp`）、边界延展策略（`Neutral` / `Negative` / `Positive`）及自动串联相切边（`Add tangent edges`）。
- **修改既有圆角（`RefilletFaceCommand`）**：选中已有圆角面直接拖拽或按 `D` 重设半径，无需删除重建。
- **抽壳与加厚（`ShellCommand` / `ThinSolidCommand`）**：选中实体生成封闭空心壳体，选中实体面则移除所选面生成开口薄壁壳体；支持双向壁厚输入（`thickness1` / `thickness2`）与 `D` 快捷调节。
- **片体延伸（`ExtensionShellCommand`）**：沿开放片体的边界边按相切（`Tangent`）或沿原曲面自然延展（`Same`）延伸指定距离。

## 直接建模（面与拓扑编辑）

Crane3D 支持无参数历史束缚的直接面编辑能力：

- **推拉/偏移面（`OffsetFaceCommand` / `ModifyFaceCommand`）**：沿面法向推拉实体面（`D`），支持附带拔模角（`A`）与切换偏移模式（`Q`）；若选中的是圆角面，`ModifyFaceCommand` 会智能路由到 `RefilletFaceCommand`。
- **直接平移面（`ActionFaceCommand`）**：选中面后按 `G`，通过平移 Gizmo 直接移动面并由内核自动延伸/裁剪相邻面。
- **拔模倾斜面（`DraftSolidCommand` / `FreestyleDraftSolidCommand`）**：选中面后按 `R`，绕指定轴或自由基准倾斜面以形成脱模斜度。
- **删除面与清除圆角（`RemoveFaceCommand` / `PurifyFaceCommand` / `RemoveEdgeCommand`）**：选中圆角/倒角面按 `Delete` 或 `X` 会自动调用 `PurifyFaceCommand` 清除倒圆并恢复原始尖角；选中普通面按 `Delete` 或 `X` 会移除面并尝试延伸周围面自动补洞。
