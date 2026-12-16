# 5. 变换、自由模式、阵列与镜像

Crane3D 沿袭了高效的键盘驱动变换交互风格：基础变换命令根据当前选择类型自动分发，并在标准 Gizmo 之外原生提供自由对齐（Freestyle）、基准点重设（Pivot）、表面贴合放置（Place）以及阵列/镜像工具。

## 上下文智能变换（Move / Rotate / Scale）

| 命令 | 快捷键 | 选中实体/曲线 | 选中面 | 选中控制点 | 选中参考图 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **移动（Move）** | `G` | `MoveItemCommand` | `ActionFaceCommand`（平移面） | `MoveControlPointCommand` | `MoveEmptyCommand` |
| **旋转（Rotate）** | `R` | `RotateItemCommand` | `DraftSolidCommand`（拔模面） | `RotateControlPointCommand` | `RotateEmptyCommand` |
| **缩放（Scale）** | `S` | `ScaleItemCommand` | — | `ScaleControlPointCommand` | `ScaleEmptyCommand` |

### 统一轴向约束与基准点控制

- **单轴锁定**：变换期间按 `X` / `Y` / `Z` 锁定世界坐标轴。
- **平面锁定**（移动与缩放）：按 `Shift + Z`（XY 平面）、`Shift + X`（YZ 平面）、`Shift + Y`（XZ 平面）锁定双轴平面。
- **屏幕平面 / 视向轴**：移动中按 `G` 沿屏幕平面移动，旋转中按 `R` 绕当前视图方向旋转，缩放中按 `S` 执行三轴等比缩放。
- **精确数值输入**：配套 `MoveDialog`、`RotateDialog`、`ScaleDialog` 支持直接输入精确 XYZ 位移、旋转角度/轴向或缩放系数。
- **重设基准点（`V`）**：变换期间按 `V` 可实时重新拾取变换中心（Pivot），配合几何捕捉实现绕任意顶点、圆心或边旋转与缩放。

## 自由模式（Freestyle，`F`）

在执行移动、旋转、缩放、拔模或镜像期间按 **`F`**，即可切换至自由模式，通过点选场景中的参考几何点完成精确对齐：

- **自由移动（`FreestyleMoveItemCommand` / `FreestyleMoveControlPointCommand`）**：点选起点与目标终点，实现“点对点”精准装配定位。
- **自由旋转与自由拔模（`FreestyleRotateItemCommand` / `FreestyleRotateControlPointCommand` / `FreestyleDraftSolidCommand`）**：点选旋转中心、起始参考方向与目标对齐方向，无需手动计算夹角即可对齐任意斜边。
- **自由缩放（`FreestyleItemScaleCommand` / `FreestyleScaleControlPointCommand`）**：点选缩放中心、参考起点与目标点，将模型精准缩放至与目标几何等长。
- **自由镜像（`FreestyleMirrorCommand`）**：点选两点自定义任意角度的镜像对称平面。

## 贴合放置与复制

- **贴合放置（`PlaceCommand`，`Ctrl + D`）**：将实体或曲线从源贴合点精准放置到目标模型的任意表面，自动对齐目标面法向，并支持快捷键微调法向偏移（`D`）、翻转朝向（`F`）、绕法向旋转（`A`）和缩放（`S`）。
- **复制并移动（`DuplicateCommand`，`Shift + D`）**：支持复制实体、曲线、边（提取为独立曲线）、面（提取为独立面片）与参考图；复制完成后自动选中新副本并进入移动状态。

## 阵列与镜像对称

- **矩形阵列（`RectangularArrayCommand`）**：沿一维或二维自定义方向生成网格阵列，支持设置两方向距离（`Distance 1/2`）与数量（`Number` / `Repeat`），并可用 `Shift + 滚轮` 实时增减份数。
- **环形阵列（`RadialArrayCommand`）**：绕指定旋转中心按极坐标分布复制，支持设置分布角度（`Degrees`）、数量（`Number`）以及沿轴向的二次重复阵列（`Repeat` / `Repeat distance`），同样支持 `Shift + 滚轮` 调数。
- **镜像对称（`MirrorCommand`，`Alt + X`）**：支持 `X` / `Y` / `Z` 及 `Shift + X/Y/Z` 快速选定对称平面，或按 `V` 重设基准点、`F` 自由选面；勾选 `Cut` 与 `Union` 可自动沿镜像面裁切原体并将对称两半布尔合并为单一完整实体。
