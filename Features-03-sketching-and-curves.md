# 3. 草图绘制、曲线编辑与自动面域

Crane3D 将二维草图与三维空间曲线统一在同一建模空间中，无需进入独立的“草图模式”即可随时在构造平面或模型表面绘制轮廓，并通过内置 2D DCEL 引擎自动提取可拉伸的闭合面域。

## 曲线与草图绘制工具

| 工具类别 | 支持命令 | 核心特性与快捷键 |
| :--- | :--- | :--- |
| **直线与折线** | `LineCommand`（`Shift + A`） | 连续绘制多段折线，`Ctrl/Cmd + Z` 撤销上一点，首尾闭合自动成面域 |
| **自由样条曲线** | `CurveCommand`（`Shift + S`） | 绘制中按 `1`–`4` 实时切换 **Hermite**、**Bezier**、**NURBS**、**Cubic Spline** 四种数学曲线 |
| **矩形** | `CornerRectangleCommand`（`Shift + Q`）、`CenterRectangleCommand`、`ThreePointRectangleCommand` | 支持对角点、中心点、任意角度三点绘制；`Alt` 切换中心/角点模式；编辑期支持 `D`（宽）/ `F`（长） |
| **圆与圆弧** | `CenterCircleCommand`（`Shift + W`）、`TwoPointCircleCommand`、`ThreePointCircleCommand`、`CenterPointArcCommand`、`ThreePointArcCommand` | 支持圆心半径、两点直径、三点外接圆及圆心/三点圆弧；编辑期支持 `D` 调半径 |
| **椭圆与多边形** | `CenterEllipseCommand`、`ThreePointEllipseCommand`、`PolygonCommand` | 椭圆支持中心或三点倾斜绘制；正多边形支持 `Shift + 滚轮` 实时增减边数、`V` 切换模式 |
| **空间螺旋与参数曲线** | `SpiralCommand`、`CharacterCurveCommand`、`SlotCommand` | 支持 3D 螺旋线（螺距/半径/角度）、数学参数方程曲线 $x(t),y(t),z(t)$ 及标准工程槽口（Rect / Ball / T 型槽） |

## 自动闭合面域提取（2D DCEL）

- **实时拓扑求交与面域识别**：当多条共面曲线在构造平面上围成封闭轮廓（包括相交、嵌套或带孔洞的图形）时，内置的平面半边数据结构引擎（`ContourManager` / 2D DCEL）会自动切分并生成独立的闭合平面区域（Region）。
- **直接驱动三维成型**：生成的面域可直接被选中用于拉伸（`ExtrudeCommand`）、旋转成型（`RevolutionCommand`）或扫掠（`EvolutionCommand`），无需手动修剪多余延伸线。

## 曲线编辑与控制点微调

- **裁剪曲线（`TrimCommand`，`T`）**：点击相交曲线上的多余区段，自动裁剪至交点位置。
- **偏移曲线（`OffsetCurveCommand`，`O`）**：将平面曲线沿所在平面向内或向外等距偏移（按 `D` 精确输入距离）。
- **合并曲线（`JoinCurvesCommand`，`J`）**：将多条端点相连的开放曲线连接为连续复合曲线。
- **桥接曲线（`BridgeCurvesCommand`）**：在两条曲线间生成平滑过渡曲线，支持 `Spline` / `Bridge` 类型、两端张力、方向翻转及 **Tangent（G1）/ G2 / G3** 连续性控制。
- **轮廓拐角圆角（`ModifyContourCommand`）**：交互式为轮廓尖角顶点添加圆角，支持单点拖拽或按 `D` 统一调节全部拐角半径。
- **曲线加宽封口（`MultilineCommand`）**：将开放曲线向两侧等距扩展为闭合带状轮廓，支持设置半宽与圆弧/平直端帽。
- **曲线重建（`RebuildCommand`，`Alt + Q`）**：使用 `Shift + 滚轮` 调整曲线控制点密度以优化平滑度。
- **控制点编辑**：切换到控制点模式（`1`）后，支持直接在视口中鼠标拖拽微调控制点（`ViewportMoveControlPointCommand`），或使用 `G` / `R` / `S` / `Delete` 对多个控制点执行精确变换、自由对齐与删除。
