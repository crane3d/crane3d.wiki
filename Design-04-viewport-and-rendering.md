# 04. 视口系统、可视化模型与 Three.js 渲染管线

> 核心源码：`src/components/viewport/Viewport.tsx`, `src/components/viewport/ViewportNavigator.ts`, `src/editor/MeshCreator.ts`, `src/visual_model/*`, `backends/smlib/src/tessellator.cc`

## 1. 视口架构 (`src/components/viewport/Viewport.tsx`)

`<crane3d-viewport>` 铺满全画幅 3D 舞台（`.gui-stage`，`100vw × 100vh`），封装 WebGL 渲染循环、相机控制、构造平面管理与多路输入分发：

```mermaid
classDiagram
    class Viewport {
        -THREE.Scene scene
        -THREE.Scene phantomsScene
        -THREE.Scene helpersScene
        -ProxyCamera camera
        -OrbitControls navigationControls
        -EffectComposer composer
        -ViewportControlMultiplexer multiplexer
        -ViewportSelector selector
        -ViewportPointControl points
        -ConstructionPlaneGenerator cplanes
        +render()
        +togglePerspective()
        +toggleXRay()
        +toggleEdges()
        +toggleFaces()
        +toggleOverlays()
        +focus()
    }
```

* **三层渲染场景**：`scene`（正式几何体与空物体）、`phantomsScene`（半透明幻影预览体）、`helpersScene`（3D Gizmo、捕捉指示器、网格与坐标轴）。
* **`ViewportControlMultiplexer`**：统一接收视口指针与滚轮事件，按当前交互上下文在 `OrbitControls`（轨道导航）、`ViewportSelector`（点击/框选拾取）与 `ViewportPointControl`（控制点拖拽）之间路由事件。
* **`ProxyCamera`**：无缝代理 `PerspectiveCamera` 与 `OrthographicCamera`，支持轴向视图对齐与选中聚焦（`focus`）。

## 2. 后处理渲染管线 (`EffectComposer`)

```mermaid
flowchart LR
    A["1. Main Scene Pass<br>(主几何场景)"] --> B["2. Hover Outline Pass<br>(悬停轮廓描边)"]
    B --> C["3. Selection Outline Pass<br>(选中轮廓描边)"]
    C --> D["4. Phantoms Pass<br>(半透明幻影预览)"]
    D --> E["5. Helpers Pass<br>(3D Gizmo 与网格)"]
    E --> F["6. Navigator Pass<br>(右上角 ViewCube 导航球)"]
    F --> G["7. Output Pass<br>(sRGB 色彩空间输出)"]
```

* **ViewCube 顶部避让与无头容错 (`ViewportNavigator.ts`)**：右上角导航球通过 `topOffset`（`44px`，窄矮窗口 `max-height: 639px` 时自适应缩放为 `84px`）避让 `40px` 顶部实色 `TitleBar`，并与下方右侧 `Snaps/Planes` 组合舱保持清晰间距；`ViewportNavigatorExecutor.getSpriteMaterial()` 对 2D Canvas 上下文做空值保护，兼容无头/JSDOM 渲染与测试环境。
* **Three.js r187 渲染与色彩管理**：基于 Three.js `0.187.0`（`WebGLRenderer` + 默认 `ColorManagement`）与统一 `three/addons/*.js` 路径；主渲染管线使用 `renderer.outputColorSpace = THREE.SRGBColorSpace`、`OutputPass`、强类型 `OutlinePass.ts`（含完整 GPU 资源释放）、`THREE.Timer` 以及适配 r187 离屏物理像素视口的 `ViewportNavigatorPass`（同时支持 `dpr=1/2`）。

## 3. B-Rep 网格细分与可视化模型 (`MeshCreator.ts`, `tessellator.cc` & `VisualModel.ts`)

```text
SMLib HandleRef (C++ B-Rep, 1:1 世界单位)
   │
   ▼  TessellateBrep (自适应包围盒容差 + Newell 耳切 + 面变法线 + 水密边界提取)
   ▼  CachedSerialMeshCreator (LRU-512 缓存，键为 handleId:generation:quality)
   ▼  VisualModelBuilder (SolidBuilder / SpaceInstanceBuilder / PlaneInstanceBuilder)
visual.Solid (Three.js Object3D)
   └── SolidLOD (high / low)
        ├── FaceGroup (合并三角网格，按 GeometryGroup 绑定 faceId)
        └── CurveGroup (LineSegments2 高精度边线 + X-Ray 透视线，绑定 edgeId)
```

* **自适应高精度网格化策略 (`backends/smlib/src/tessellator.cc`)**：
  * 按 B-Rep 包围盒对角线自适应缩放 `chordHeightTolerance`，结合 `SmApiTessellate` 诊断与 `bAllowPartial` / 仅角度 / SMLib 默认参数降级，确保薄壁曲面无破洞且空 B-Rep 安全返回空网格。
  * 遍历 `OuterPolyLoop` 执行 Newell 平面耳切与面内顶点索引共享，提取精确面变顶点法线（不跨锐边串色），并通过 $O(1)$ 面积加权法向绕序校验保证封闭体朝向一致。
  * 直接基于已重映射的 `SmPolyFace->GetOriginalFace()` 提取水密边界折线（带面偶与 `SmApiTessellateBoundaries` 回退）。
  * `TessellationOptions` 与 `MeshCreator` 暴露可选 `maxEdgeLength` 与 `maxAspectRatio` 参数用于精细网格控制。
* **`CachedSerialMeshCreator`**：按 `${handle.id}:${handle.generation}:${quality}` 缓存 SMLib 细分网格（容量 512），显著降低撤销/重做与重复预览时的重复细分开销。
* **多级精度与曲线控制点**：区分正式实体高精度、曲线/面域常规精度与交互预览快速精度；`SpaceInstanceBuilder.fromKernelCurve()` 同步生成曲线控制点 `position` / `color` 缓冲并绑定 `Layers.ControlPoint` 图层，支撑视口控制点拾取与拖拽编辑。

## 4. 材质系统与渲染模式 (`RenderedSceneBuilder.ts` & `MaterialDatabase.ts`)

| 材质模式 (`MaterialMode`) | 视觉表现说明 |
| :--- | :--- |
| **`matcap`** | 默认模式，使用工作室 MatCap 贴图检查曲面连续性与高光走势 |
| **`colored-matcap`** | 在 MatCap 光照基础上叠加对象自定义颜色 |
| **`colored-silhouette`** | 扁平彩色剪影模式，用于检查轮廓比例 |
| **`black-silhouette`** | 纯黑剪影模式，用于评估剪影识别度 |
| **Rendered (Physical)** | 基于物理的 PBR 材质与 HDRI 环境光照 |

`MaterialDatabase` 同时维护选中面、悬停面、未选中/选中边线及控制点的专用高亮材质。

## 5. 纯 Three.js 屏幕容差射线检测 (`VisualModelRaycasting.ts` & `GeometryPicker.ts`)

`VisualModelRaycasting.ts` 完全移除旧内核求交依赖，基于纯 Three.js 实现了带屏幕像素容差与拓扑优先级的 CAD 专用 `raycast()`：
1. **`ControlPoint.raycast`**（优先级 `1`）：按相机距离动态缩放屏幕拾取半径。
2. **`Curve3D.raycast` & `CurveEdge.raycast`**（优先级 `2` / `3`）：引入屏幕像素容差，解决 1px 细长边难以点中的问题。
3. **`Region.raycast` & `Face.raycast`**（优先级 `4` / `4.1`）：基于三角网格精确命中并返回 `topologyItem` 与持久化 `faceId`。

`GeometryPicker` 综合**拓扑优先级 + 射线深度**对命中结果排序，确保在实体表面上也能稳定拾取边缘与控制点。
