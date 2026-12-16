# 05. 拓扑选择系统与三维几何捕捉 (Selection & Snapping)

> 核心源码：`src/selection/*`, `src/editor/snaps/*`, `src/editor/LayerManager.ts`, `src/command/point-picker/*`

## 1. 多粒度拓扑选择系统 (`src/selection/`)

选择系统将**选区数据存储**、**视口输入拾取**与**选择逻辑策略**完全解耦：

```mermaid
graph TD
    User["User Input (Click / Drag / Hover)"] --> ViewportSelector["ViewportSelector"]
    ViewportSelector --> Commands["Selection Commands<br>(Click / Box / DblClick / DeselectAll)"]
    Commands --> Executor["ChangeSelectionExecutor"]
    Executor --> Strategy["ClickStrategy / HoverStrategy"]
    Strategy --> SelectionDB["SelectionDatabase"]
    SelectionDB --> Selected["selected (8 类 TypedSelection)"]
    SelectionDB --> Hovered["hovered (8 类 TypedSelection)"]
    SelectionDB --> Mode["SelectionModeSet"]
    Mode --> LayerManager["LayerManager (更新可见与可射线检测图层)"]
```

### 1.1 `SelectionDatabase` 与 8 类 `TypedSelection`
`SelectionDatabase` 维护 `selected`（已选）和 `hovered`（悬停）两套集合，每套包含 8 个泛型容器（内部仅存对象/拓扑 ID，避免对象引用泄漏并支持瞬时 Memento 快照）：
* **拓扑子元素**：`FaceSelection`、`EdgeSelection`、`ControlPointSelection`
* **独立几何体**：`SolidSelection`、`CurveSelection`、`RegionSelection`
* **组织节点**：`GroupSelection`、`EmptySelection`

### 1.2 选择模式与 `LayerManager` 图层联动
`SelectionModeSet` 控制当前激活的选择模式（`ControlPoint`、`CurveEdge`、`Face`、`Solid`、`Curve`、`Region`、`Empty`）。切换模式时 `LayerManager.selectionModeChanged()` 自动更新 Three.js `_visible` 与 `_intersectable` 图层掩码：
* 启用 `ControlPoint` 模式时自动显示曲线控制点图层。
* 开启 **X-Ray 模式** 时启用 `CurveEdge_XRay` 与 `CurveFragment_XRay` 图层，允许穿透遮挡面拾取背面边线。

### 1.3 选择交互策略 (`Click.ts` & `ChangeSelectionExecutor.ts`)
* **修饰键 (`ChangeSelectionModifier`)**：默认 `Replace`、`Shift` 加选（`Add`）、`Alt` 减选（`Remove`）。
* **拓扑钻取与扩展**：在 `Solid` 模式下单击选中实体，再次单击其面/边可钻取子拓扑并取消父体选中；双击实体任意部位选中整个 `Solid`；配合 `Extend` 可扩展选中相切边链或闭合边界环。
* **方向框选 (`Boxcaster.ts`)**：从左向右拖拽执行全包含框选（Contains），从右向左拖拽执行相交框选（Intersects）。
* **信号聚合 (`aggregate`)**：单次操作结束时合并派发 `selectionDelta` / `hoverDelta` 信号，避免 UI 多次重绘。

## 2. 三维几何捕捉系统 (`src/editor/snaps/`)

捕捉系统基于 SMLib `IKernelQueries`（`closestPointOnCurve`、`closestPointOnFace`、`intersectCurves`、`intersectCurveBrep`、规范曲线几何信息与解析 Frenet 导数）与 `HandleRef` 提供精确几何吸附：

```mermaid
classDiagram
    class Restriction {
        <<interface>>
        +isValid(pt: Vector3): boolean
        +project(point: Vector3, snapToGrid?): SnapProjection
    }
    class Snap {
        <<abstract>>
        +project(point, snapToGrid): SnapProjection
        +restrictionFor(point): Restriction
        +additionalSnapsFor(point): RaycastableSnap[]
        +additionalSnapsGivenPreviousSnap(point, lastPickedSnap): Snap[]
    }
    Restriction <|.. Snap
    Snap <|-- PointSnap
    Snap <|-- AxisSnap
    Snap <|-- RaycastableSnap
    RaycastableSnap <|-- CurveSnap
    RaycastableSnap <|-- FaceSnap
    PointSnap <|-- EdgePointSnap
    PointSnap <|-- CircleCenterPointSnap
```

### 2.1 三大捕捉类别 (`SnapManager.ts`)
1. **基础捕捉 (`Basic Snaps`)**：全局坐标原点（`originSnap`）及 X/Y/Z 坐标轴。
2. **几何特征捕捉 (`Geometry Snaps`)**：随 `GeometryDatabase` 对象增删动态注册，涵盖端点、中点、圆弧/圆心、象限点、曲线最近点与曲面表面捕捉。
3. **交点捕捉 (`Cross Snaps`)**：通过 `CrossPointDatabase` 自动计算共面曲线之间的交点（`CrossPointSnap`）。

### 2.2 约束、衍生捕捉与增量缓存
* **几何约束 (`OrRestriction`)**：将点输入约束在直线、平面或候选约束并集内。
* **上下文衍生捕捉**：基于原生 SMLib 规范曲线信息与解析 Frenet 导数，光标吸附到曲线时动态生成**切线（Tangent）**、**法线（Normal）**与**副法线（Binormal）**参考轴；连续拾取两点涉及两条曲线时自动计算**公切线（Tan/Tan）**捕捉点。
* **增量几何缓存 (`SnapManagerGeometryCache.ts`)**：监听对象增删与隐藏信号增量更新缓存，在 `PointPicker` 中结合屏幕像素距离与权重输出最佳 `{ position, orientation }` 捕捉投影。
