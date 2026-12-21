# Crane3D 交互建模架构、典型命令剖析与全量命令盘点

> 相关专题文档：
> - 事件系统全流程：`docs/topics/event.md`
> - 渲染与 Three.js 管线：`docs/topics/visulizatoin.md`
> - 数据模型与生命周期：`docs/topics/data.md`

---

## 1. 事件驱动交互建模的核心原则展开

在 `docs/topics/event.md` 中，我们将 Crane3D 的事件系统抽象为 **“输入 → 命令 → 几何 → 显示”** 的单向驱动闭环。落到“交互建模”这一核心业务层，这一架构体现为四条可复用的工程原则：

### 原则一：输入归口与上下文路由（Hover-First + 状态驱动）
- **原始输入零散，语义入口唯一**：无论是键盘快捷键、鼠标右键短按（`< 200ms` 且位移 `< 4px` 合成 `mouse2`）、滚轮（捕获期合成 `wheel+up/down`）、HTML 菜单按钮还是 Electron 原生菜单，最终都会收敛为冒泡 DOM `CustomEvent`，统一由 `CommandRegistry` 分发。
- **上下文决定按键含义**：命令执行时在 `document.body` 上挂载 `command="..."`（以及选点/手柄阶段的 `gizmo="..."`）属性。同一个键（如 `Enter`、`Esc`、`R`、`D`、`Q/W/E`）在不同命令与悬停区域下自动匹配不同行为，无需在全局写庞大的 `if/else` 状态分支。

### 原则二：命令只做“交互编排”，不碰底层 DOM 与渲染细节
- 具体的建模命令（`Command` 子类）**绝不直接写 `addEventListener` 或操作 Three.js 场景**，而是用 `async / await` 像写剧本一样编排六类标准交互原语：
  1. **`PointPicker`（3D 选点器）**：独占视口选点控制，融合射线拾取、施工平面与 `SnapManager` 捕捉，输出精确 3D 点与法向/坐标系。
  2. **`ObjectPicker`（对象拾取器）**：按指定拓扑粒度（Solid / Face / Edge / Curve / Region）与数量上下限采集场景对象。
  3. **`AbstractGizmo` / `CompositeGizmo`（3D 操纵手柄）**：将屏幕拖拽投影为 3D 距离、角度、轴向或缩放增量，并通过 `THREE.EventDispatcher` 锁死轨道导航。
  4. **`AbstractDialog`（参数面板）**：非模态悬浮表单，支持 `NumberScrubber` 拖拽/输入数值，并提供 `dialog.prompt()` 多槽位拾取引导。
  5. **`CommandKeyboardInput`（`KeyboardGizmo`）**：在命令存活期临时响应模式切换（如布尔并/差/交 `Q/W/E/R`、切换自由模式 `F`、重选枢轴 `V`、撤销上一点）。
  6. **`Quasimode`（准模式）**：按住 `Tab` 临时切入 `viewport-selector[quasimode]`，在不中断当前命令的前提下动态增删选中的边或面。

### 原则三：参数驱动几何工厂，信号反向驱动显示
- **双阶段几何生命周期**：交互原语每产生一次鼠标移动或数值微调，就更新 `GeometryFactory` 的参数并调用 `factory.update()`——工厂调用 SMLib 内核计算并向 `GeometryDatabase` 写入**临时预览几何**（派发 `temporaryObjectAdded` / `factoryUpdated`）；只有当用户最终确认时，才调用 `factory.commit()` 清除预览、提交正式几何体并写入 `History` 撤销栈。
- **显示完全被动响应**：命令与工厂不直接调用渲染函数，而是通过 `EditorSignals` 广播状态变化，`RenderedSceneBuilder` 与 `Viewport` 监听信号后自动更新 Three.js 场景、高亮轮廓（`OutlinePass`）与 Outliner 树视图。

### 原则四：生命周期绑定与自动回滚（`.resource(this)`）
- 命令内创建的每一个 `Factory`、`PointPicker`、`ObjectPicker`、`Gizmo`、`Dialog`、`KeyboardGizmo` 都会链式调用 `.resource(this)` 注册到当前命令的 `CancellableRegisterable` 资源池中。
- 无论命令是正常完成、按 `Esc` 取消、被新命令抢占中断，还是中途抛出异常，框架都会自动按逆序调用所有资源的 `cancel()` / `dispose()`——临时预览几何自动清除、瞬态热键与监听自动卸载、被修改的图层自动恢复（`this.ensure(...)`）。

```mermaid
flowchart LR
    Input["原始输入 (键盘/鼠标/滚轮/菜单)"] --> CR["CommandRegistry (上下文路由)"]
    CR --> Cmd["Command.execute() (async/await 交互编排)"]
    subgraph Primitives["六大标准交互原语"]
        PP["PointPicker (3D 选点捕捉)"]
        OP["ObjectPicker (拓扑对象拾取)"]
        GZ["AbstractGizmo (3D 拖拽手柄)"]
        DL["AbstractDialog (非模态参数面板)"]
        KB["KeyboardGizmo (命令期热键)"]
        QM["Quasimode (Tab 临时改选)"]
    end
    Cmd --> Primitives
    Primitives -- "实时更新参数" --> Fac["GeometryFactory (update 预览 / commit 提交)"]
    Fac -- "SMLib 内核计算" --> DB["GeometryDatabase & History"]
    DB -- "EditorSignals 广播" --> View["RenderedSceneBuilder & Viewport (Three.js) & Outliner"]
```

---

## 2. 典型案例一：旋转交互设计深度剖析（`RotateCommand` 与视图旋转对比）

在 3D CAD 中，“旋转”包含两个完全不同层次的交互：一是**旋转选中物体/面的建模变换命令（`RotateCommand`）**，二是**旋转观察视角的视图导航命令（`OrbitControls` 与 `viewport:navigate:*`）**。下面先深度拆解 `RotateCommand` 如何落地完整的交互闭环，再对比纯视图旋转的设计差异。

### 2.1 建模旋转命令（`RotateCommand` → `RotateItemCommand`）

核心源码：`src/commands/translate/TranslateCommand.ts`、`RotateGizmo.ts`、`RotateDialog.tsx`、`RotateKeyboardGizmo.ts`、`FreestyleTranslateCommand.ts`。

#### 阶段 1：上下文多态分发（按 `R` 键触发）
用户按下 `R` 键，经 `KeyboardEventManager` → `CommandRegistry` 入队 `RotateCommand`。`RotateCommand` 本身不做任何几何计算，而是检查当前选择集 `editor.selection.selected` 并透明转发给对应子命令：
- 选中**面（Face）** → 入队 `DraftSolidCommand`（拔模/面旋转）；
- 选中**实体或曲线（Solid / Curve）** → 入队 `RotateItemCommand`；
- 选中**控制点（ControlPoint）** → 入队 `RotateControlPointCommand`；
- 选中**参考图（Empty）** → 入队 `RotateEmptyCommand`。

#### 阶段 2：并行装配交互原语与双向绑定
进入 `AbstractRotateCommand.execute()`（`TranslateCommand.ts:200-227`）：
1. **计算默认枢轴点**：调用 `computeCentroid(objects)` 计算选中对象的质心作为默认旋转中心 `pivot`。
2. **创建工厂与三类原语**：
   - `rotate = new RotateItemFactory(...).resource(this)`（持有 `items`、`pivot`、`axis`、`angle`）；
   - `gizmo = new RotateGizmo(rotate, editor)`（包含 `x`/`y`/`z` 三个 `AxisAngleGizmo` 圆环、`screen` 屏幕平面旋转环，以及遮挡球 `occluder`）；
   - `dialog = new RotateDialog(rotate, editor.signals)`（角度与轴向数值面板）；
   - `keyboard = new RotateKeyboardGizmo(editor)`（监听 `V` 重选枢轴、`F` 切换自由旋转）。
3. **建立 Dialog ↔ Gizmo ↔ Factory 双向联动**：
   - `dialog.execute()`：参数面板数值改变 → 调用 `await rotate.update()` 实时生成临时旋转预览；点击 `OK`/`Cancel` 触发 `this.finish()` / `this.cancel()`。
   - `gizmo.execute()`：内部维护 `QuaternionStateMachine`（记录原始姿态与连续多次拖拽的累积旋转），拖拽任一轴环时更新 `params.axis` 与 `params.angle` → 回调中调用 `rotate.update()` 并调用 `dialog.render()` 同步刷新面板角度读数；拖拽屏幕环 `screen` 时自动取相机朝向 `cameraZ` 并对接近世界坐标轴的方向做浮点对齐吸附。
4. **枢轴点定位（`choosePivot`）**：
   - 默认直接使用质心 `fallback`；
   - 若用户按 `V` 触发重选枢轴，命令会先 `finish()` 提交当前已旋转的几何（确保捕捉点数据库更新到最新位置），再入队一个 `choosePivot = true` 的新 `RotateItemCommand`：此时先 `gizmo.disable()`，启动 `PointPicker` 让用户在 3D 空间捕捉新枢轴点与法向坐标系，同时实时移动 `gizmo.setPosition(pivot)` / `setOrientation(orientation)`，选定后再 `gizmo.enable()`。
5. **切换自由旋转（`F` 键）**：
   - `keyboard.execute()` 捕获 `'free'` 后同样先 `finish()` 当前变换，再链式入队 `FreestyleRotateItemCommand`（改用 `PointPicker` 三点定轴与起始/终止参考向量）。
6. **挂起等待与提交**：
   - 执行 `await this.finished` 挂起协程，直到用户按 `Enter`、右键短按（`mouse2`）或点 Dialog `OK`；
   - 调用 `await rotate.commit()` 将临时旋转体替换为正式实体、写入撤销栈，并重新选中变换后的对象。

```mermaid
sequenceDiagram
    actor User as 用户
    participant CR as CommandRegistry
    participant RC as RotateCommand / RotateItemCommand
    participant Gizmo as RotateGizmo (X/Y/Z/Screen)
    participant Dialog as RotateDialog
    participant KB as RotateKeyboardGizmo
    participant Fac as RotateItemFactory (SMLib)
    participant View as Viewport & RenderedSceneBuilder

    User->>CR: 按 R 键 → command:rotate
    CR->>RC: RotateCommand 多态路由 → RotateItemCommand
    RC->>Fac: 创建 RotateItemFactory (计算默认质心 pivot)
    par 并行启动三类原语
        RC->>Gizmo: gizmo.execute() (挂入 helpersScene, 绑定轴环)
        RC->>Dialog: dialog.execute() (signals.dialogAdded 弹出面板)
        RC->>KB: keyboard.execute() (监听 V=重选枢轴 / F=自由旋转)
    end

    alt 交互路径 A：3D 拖拽旋转环
        User->>Gizmo: pointerdown 命中 X/Y/Z/Screen 环
        Gizmo->>View: dispatchEvent('start') → disableControls() 锁死视角导航
        loop pointermove 拖拽中
            Gizmo->>Gizmo: QuaternionStateMachine 计算旋转轴与角度
            Gizmo->>Fac: rotate.update() → 生成临时预览几何
            Fac->>View: signals.temporaryObjectAdded + factoryUpdated → 刷新画面
            Gizmo->>Dialog: dialog.render() → 同步角度数值
        end
        User->>Gizmo: pointerup → state.push() + enableControls()
    else 交互路径 B：Dialog 修改角度数值
        User->>Dialog: 拖拽或输入 NumberScrubber
        Dialog->>Fac: await rotate.update() → 刷新预览
    else 交互路径 C：按 V 重选枢轴 / 按 F 切自由模式
        User->>KB: 按 V 或 F
        KB->>RC: finish() 提交当前姿态并入队新命令 (choosePivot / Freestyle)
    end

    User->>CR: Enter / 右键 mouse2 / 点击 OK
    RC->>Fac: await rotate.commit() → 提交正式模型 + 写入 History
    Fac->>View: signals.objectReplaced + factoryCommitted → 清除 Gizmo/Dialog
```

### 2.2 对比：纯视图导航与视角旋转命令（`OrbitControls` & `viewport:navigate:*`）

如果“视图旋转”指的是**旋转相机视角**，其事件流与建模命令有本质区别——它**不进入 `CommandExecutor` 串行队列，也不触发 `GeometryFactory` 与 `History`（除对齐面取消选中外）**，因此可以随时在任何建模命令执行中途无缝穿插：

| 维度 | 视图自由旋转（`OrbitControls`） | 标准视角切换（`viewport:navigate:*`） | 建模旋转（`RotateCommand`） |
| :--- | :--- | :--- | :--- |
| **触发入口** | 画布中键/右键拖拽（`orbit-controls` keymap 映射 `mouse1/mouse2`） | `Viewport.tsx:150-167` 注册的 `viewport:navigate:front/right/top/selection`、`viewport:focus`、右上角导航球 `ViewportNavigatorGizmo` | `CommandRegistry` → `CommandExecutor` 串行队列 |
| **驱动对象** | 直接修改 Three.js `camera` 与 `controls.target` | `ViewportGeometryNavigator.navigate()` 驱动相机四元数平滑插值动画，并更新视口 `ConstructionPlane`（选面对齐时顺带入队 `NavigateCommand` 取消该面选中） | 驱动 `RotateItemFactory` 修改 SMLib 几何实体 |
| **互斥机制** | 派发 `start` → `Viewport.disableControls(navigationControls)` 临时锁死选点/选择/Gizmo，并更新 `Editor.activeViewport`；`end` 恢复 | 仅在相机动画期间驱动重绘，不中断当前建模命令 | 拖拽 Gizmo 时反向锁死 `OrbitControls` |

---

## 3. 典型案例二：画直线命令（`LineCommand`）交互设计深度剖析

核心源码：`src/commands/curve/CurveCommand.ts`、`CurveFactory.ts`、`CurveKeyboardGizmo.ts`、`src/command/point-picker/PointPicker.ts`。

`LineCommand` 继承自 `CurveCommand`，仅覆写了两处配置：将几何类型设为 `gk.SpaceType.Polyline3D`（折线/多段直线，区别于父类的 `Hermit3D` 样条曲线），并使用 `LineKeyboardGizmo`。它完美展现了 Crane3D **“连续选点 + 双工厂实时预览 + 动态闭合捕捉 + 异常即结束”** 的草图绘制范式。

### 完整交互步骤拆解

1. **环境准备与自动恢复（L15-16）**：
   - 命令启动后调用 `this.editor.layers.showControlPoints()` 打开控制点显示层，便于用户观察和捕捉已有曲线顶点；
   - 紧接着注册 `this.ensure(() => this.editor.layers.hideControlPoints())`，确保无论命令成功还是按 `Esc` 取消，退出时必定还原图层状态。
2. **双工厂架构（`CurveWithPreviewFactory`）**：
   - `makeCurve` 内部同时封装了**已确定点序列的主工厂**和**跟随鼠标移动的橡皮筋预览子工厂 `makeCurve.preview`**，并绑定当前活动视口的施工平面 `editor.activeViewport?.constructionPlane`。
3. **注册命令期快捷键（`LineKeyboardGizmo`）**：
   - 并行启动 `keyboard.execute(...)`：
     - 收到 `'undo'`（退格/撤销上一点）：同时调用 `pointPicker.undo()` 与 `makeCurve.undo()` 回退最后一个顶点，重算主曲线并刷新动态捕捉点；
     - 收到 `'type'`：支持绘制中途热切换曲线类型并立即 `makeCurve.update()`。
4. **无限循环选点与橡皮筋预览（L40-60）**：
   - 每次循环前调用 `addSnaps(makeCurve, pointPicker)`：当已有足够点数可构成闭合环（`makeCurve.canBeClosed`）时，向 `PointPicker` 动态注入所有历史顶点的 `PointSnap`，并特别把起点标记为带提示文案的 `new PointSnap("Closed", makeCurve.startPoint)`。
   - 调用 `await pointPicker.execute(onMove, { rejectOnFinish: true }).resource(this)`：
     - **鼠标移动回调 `onMove`**：每次指针移动与捕捉计算完成后，将当前点赋值给 `makeCurve.preview.last` 和 `snap`，若点数足够则 `await makeCurve.preview.update()`，实时在 3D 视口中渲染跟随鼠标的下一段预览直线；
     - **鼠标左键点击**：`PointPicker` resolve 返回 `{ point, info: { snap } }`；
     - **自动闭合判断**：调用 `makeCurve.wouldBeClosed(point)` 检测新点是否与起点重合——若重合则设 `makeCurve.closed = true` 并主动 `throw new Finish()` 跳出循环；
     - **追加顶点**：否则 `makeCurve.push(point)` 并 `makeCurve.update()` 将该段直线固化进当前临时曲线，进入下一次 `while (true)` 循环。
5. **优雅终止与提交（L56-65）**：
   - 用户按 `Enter` 或右键短按（`mouse2`）触发 `point-picker:finish`：由于传入了 `{ rejectOnFinish: true }`，`PointPicker` 会 reject 一个 `Finish` 信号异常；
   - `catch (e)` 捕获到 `Finish` 后 `break` 跳出循环（若是 `Esc` 取消产生的 `Cancel` 异常则继续向外抛出，由 `CommandExecutor` 触发全资源回滚）；
   - 跳出循环后调用 `makeCurve.preview.cancel()` 销毁最后一段悬空橡皮筋，再调用 `await makeCurve.commit()` 将完整折线提交入库、写入撤销栈，并自动把新生成的曲线加入当前选择集。

```mermaid
sequenceDiagram
    actor User as 用户
    participant LC as LineCommand (CurveCommand)
    participant PP as PointPicker & SnapManager
    participant KB as LineKeyboardGizmo
    participant Fac as CurveWithPreviewFactory (主+Preview)
    participant DB as GeometryDatabase & Viewport

    User->>LC: Shift+A 启动 command:line
    LC->>DB: layers.showControlPoints() + ensure(hide)
    LC->>Fac: 创建 CurveWithPreviewFactory (type=Polyline3D)
    LC->>KB: 并行启动 keyboard.execute() (监听 undo / type)

    loop while (true) 连续选点循环
        LC->>PP: addSnaps() 注入历史顶点与 "Closed" 起点捕捉
        LC->>PP: await pointPicker.execute(onMove, { rejectOnFinish: true })

        loop 鼠标移动（橡皮筋预览）
            User->>PP: pointermove (射线拾取 + 施工平面 + 捕捉)
            PP->>Fac: preview.last = point → preview.update()
            Fac->>DB: temporaryObjectAdded → 视口实时显示预览线段
        end

        alt 左键点击确定新点
            User->>PP: 左键点击
            PP-->>LC: resolve({ point, snap })
            alt wouldBeClosed(point) == true
                LC->>LC: closed = true; throw new Finish() (跳出循环)
            else 普通顶点
                LC->>Fac: push(point) → makeCurve.update() (刷新临时折线)
            end
        else 键盘撤销上一点 (undo)
            User->>KB: 触发 undo
            KB->>PP: pointPicker.undo()
            KB->>Fac: makeCurve.undo() → update()
        else 右键 mouse2 / Enter 结束绘制
            User->>PP: point-picker:finish
            PP-->>LC: reject(new Finish()) → catch 后 break 跳出循环
        end
    end

    LC->>Fac: makeCurve.preview.cancel() (清除悬空预览段)
    LC->>Fac: await makeCurve.commit() (提交正式 Polyline3D)
    Fac->>DB: objectAdded + factoryCommitted + 写入 History
    LC->>DB: selection.selected.addCurve(result) + 隐藏控制点层
```

---

## 4. 全软件交互逻辑模式总结（7 大交互模式）

在对 Crane3D 全代码库所有命令（含 `src/commands/`、`Viewport` 视图命令、`Editor` 全局命令及选择/大纲命令）进行逐一盘点后，所有交互逻辑可归纳为 **7 种标准模式**：

```mermaid
flowchart TB
    M1["模式一：即时直执型 (One-Shot)"]
    M2["模式二：上下文多态分发型 (Polymorphic Dispatcher)"]
    M3["模式三：多阶段选点构造型 (Sequential Point-Picking)"]
    M4["模式四：选点构造 + 精调链式型 (Construct-then-Refine)"]
    M5["模式五：Gizmo + Dialog 双向精调型 (Dual-Bound Refinement)"]
    M6["模式六：多槽位 Prompt 引导拾取型 (Multi-Slot Prompting)"]
    M7["模式七：准模式动态改选型 (Quasimode-Augmented)"]

    M2 -. "按选中拓扑类型分发" .-> M1
    M2 -. "按选中拓扑类型分发" .-> M5
    M3 -. "进阶：构造后自动进入编辑" .-> M4
    M4 -. "后段复用" .-> M5
    M5 -. "叠加多对象拾取槽位" .-> M6
    M5 -. "叠加 Tab 临时改选" .-> M7
```

| 模式编号与名称 | 核心原语组合 | 典型交互特征 | 代表命令 |
| :--- | :--- | :--- | :--- |
| **模式一：即时直执型** | 无交互原语（直接调用 Factory 或状态 API） | 无等待挂起，基于当前选择集/视口立即完成操作并提交 | `Viewport` 视图命令、`JoinCurves`、`PurifyFace`、`Hide/Lock/Group`、`Delete` 叶子命令 |
| **模式二：上下文多态分发型** | 仅检测 `selection.selected` + `editor.enqueue()` | 同一快捷键/入口按选中对象类型（Solid/Face/Edge/Curve/ControlPoint/Empty）动态路由到专用子命令 | `Move`、`Rotate`、`Scale`、`Delete`、`ModifyFace`、`Shell`、`Duplicate` |
| **模式三：多阶段选点构造型** | `PointPicker`（串行/循环）+ 辅助预览 Factory（+ 可选 `KeyboardGizmo`） | 依次在 3D 空间拾取 2~N 个点，中间用辅助线/矩形实时预览，最后一点或 `Finish` 直接提交 | `Line`、`Curve`、`ThreePointArc`、`CenterEllipse`、`Sphere`、`Polygon`、`Freestyle*` 系列 |
| **模式四：构造 + 精调链式型** | 前段 `PointPicker` → 后段内嵌或 `enqueue()` 进入 `Gizmo + Dialog` | 兼顾快速草绘与精确参数调整：先选点定形，再无缝切入 3D 手柄与参数面板微调 | `CornerBox`、`Cylinder`、`Spiral`、`Revolution`、`Slot`、`CenterCircle`→`EditCircle`、`*Rectangle`→`Edit*Rectangle` |
| **模式五：Gizmo + Dialog 双向精调型** | `Gizmo` + `Dialog`（+ 可选 `KeyboardGizmo`）+ `await this.finished` | 对已选对象立即弹出 3D 手柄与参数面板并双向联动刷新，确认后提交（含纯 Dialog/Keyboard 变体） | `RotateItem`、`MoveItem`、`ScaleItem`、`DraftSolid`、`ThinSolid`、`ExtensionShell`、`OffsetCurve`、`SetMaterial` |
| **模式六：多槽位 Prompt 引导拾取型** | `Dialog.prompt()` + `ObjectPicker` / `PointPicker` + `Gizmo` + `KeyboardGizmo` | 面板提供多个具名拾取槽位（如目标体/工具体/路径曲线），引导用户依次或随时重选输入对象并实时预览 | `Boolean`、`Cut`、`Extrude`、`Pipe`、`Evolution`、`Loft`、`RadialArray`、`RectangularArray`、`Mirror`、`Trim` |
| **模式七：准模式动态改选型** | 模式五/六 + `Quasimode`（按住 `Tab` 切入 `viewport-selector[quasimode]`） | 在精调参数期间随时按住 `Tab` 增删目标边/面而不中断命令、不丢失已调参数 | `FilletSolidCommand`、`OffsetFaceCommand` |

---

## 5. 全量命令交互逻辑盘点

以下按功能域盘点 Crane3D 代码库中**全部命令**，逐一标注其所属**交互模式**、**核心原语**与**简要交互流程**。

### 5.1 视图、选择、场景管理与文件命令

| 命令名称 / 标识符 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `viewport:navigate:front/right/top/back/left/bottom/selection` | `Viewport.tsx` | **模式一** | 视口命令 + `ViewportGeometryNavigator` | 相机平滑插值对齐至目标正交方向或选中面法向，同步切换施工平面；对齐面时入队 `NavigateCommand` 取消该面选中 |
| `viewport:focus` | `Viewport.tsx` | **模式一** | 视口命令 + `OrbitControls.focus()` | 计算当前选中对象（无选中时为全部可见物体）包围盒，平滑缩放平移相机对焦 |
| `viewport:toggle-orthographic/edges/faces/x-ray/overlays` | `Viewport.tsx` | **模式一** | 视口命令 | 即时切换透视/正交相机、线框边、面、X-Ray 透视与辅助叠加层可见性 |
| `viewport:grid:selection/incr/decr` | `Viewport.tsx` | **模式一** | 视口命令 | 按选中对象设置施工平面，或将网格间距放大 2 倍 / 缩小 0.5 倍 |
| `file:new/open/save/save-as/import`、`edit:undo/redo/copy/paste/repeat-last-command`、`settings:orbit-controls:*` | `Editor.ts`、`Clipboard.ts` | **模式一** | `Editor` 全局命令 / IPC 对话框 | 执行文件新建/打开/保存/导入、撤销重做、剪贴板复制粘贴、重复上条命令或切换轨道操作预设 |
| `ClickChangeSelection` / `DblClickChangeSelection` / `BoxChangeSelection` / `OutlinerChangeSelection` / `CreatorChangeSelection` / `ConvertCommand` | `ViewportSelector.ts`、`Outliner.tsx`、`Creators.tsx`、`SelectionConversionStrategy.ts` | **模式一** | `CommandLike` | 单击/双击/框选/大纲/创建者面板更新选择集，或转换选择拓扑粒度（`Ctrl+1~4`），写入选择历史 |
| `DeselectAllCommand` | `CommandLike.ts` | **模式一** | `CommandLike` | 立即清空当前选择集 |
| `LockSelected` / `HideSelected` / `HideUnselected` / `InvertHidden` / `UnhideAll` | `CommandLike.ts` | **模式一** | `CommandLike` | 批量切换选中/未选中节点的锁定或隐藏状态，触发 `sceneGraphChanged` |
| `GroupSelected` / `UngroupSelected` | `CommandLike.ts` | **模式一** | `CommandLike` | 将选中节点打包为新 `Group` 或解散分组 |
| `ToggleVisibility` / `ToggleHidden` / `ToggleSelectable` / `SetName` | `OutlinerItems.tsx` | **模式一** | `CommandLike` | Outliner 节点行内开关显示/锁定或双击内联重命名 |
| `ImportCommand` | `CommandLike.ts` | **模式一** | `CommandLike` | 将拖入或选择的文件按当前活动视口施工平面导入场景 |
| `ExportCommand` | `CommandLike.ts` | **模式五**（纯 Dialog） | `Dialog` + `ExportFactory` | 弹出导出参数面板实时预览网格化结果，确认后导出文件 |
| `RebuildCommand` | `CommandLike.ts` | **模式五**（纯 Keyboard） | `KeyboardGizmo` + `RebuildFactory` | 滚轮/键盘增减曲线重建控制点数实时预览，确认提交 |
| `SetMaterialCommand` | `SetMaterialCommand.ts` | **模式五**（纯 Dialog） | `MaterialDialog` | 弹出 PBR 材质属性面板实时预览颜色/粗糙度/金属度，确认应用 |
| `RemoveMaterialCommand` | `SetMaterialCommand.ts` | **模式一** | `CommandLike` | 立即移除选中对象的自定义材质 |

---

### 5.2 二维草图与曲线命令

| 命令名称 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `LineCommand` | `curve/CurveCommand.ts` | **模式三** | `PointPicker` + `KeyboardGizmo` + `CurveWithPreviewFactory` | 连续选点绘制折线（`Polyline3D`），实时橡皮筋预览、支持撤销上一点与起点自动闭合，右键/`Enter` 提交 |
| `CurveCommand` | `curve/CurveCommand.ts` | **模式三** | `PointPicker` + `KeyboardGizmo` + `CurveWithPreviewFactory` | 同 `LineCommand`，默认绘制 3D Hermite/样条曲线，支持绘制中途热切换曲线类型 |
| `CenterCircleCommand` | `circle/CircleCommand.ts` | **模式四** | `PointPicker` + `KeyboardGizmo` → `EditCircleCommand` | 选圆心 → 选半径点预览（支持键盘切模式）→ 提交后自动入队 `EditCircleCommand` 精调 |
| `TwoPointCircleCommand` | `circle/CircleCommand.ts` | **模式四** | `PointPicker` + `KeyboardGizmo` → `EditCircleCommand` | 选直径两点绘制圆 → 提交后自动入队 `EditCircleCommand` |
| `ThreePointCircleCommand` | `circle/CircleCommand.ts` | **模式四** | `PointPicker` → `EditCircleCommand` | 依次选圆周三点预览生成圆 → 提交后自动入队 `EditCircleCommand` |
| `EditCircleCommand` | `circle/CircleCommand.ts` | **模式五** | `CircleDialog` + `CircleGizmo` | 半径手柄与参数面板双向联动微调圆半径，确认提交 |
| `CenterPointArcCommand` | `circle/CircleCommand.ts` | **模式三** | `PointPicker` + `LineFactory` 预览 | 选圆心 → 选起点（辅助线预览半径）→ 选终点角度预览圆弧并提交 |
| `ThreePointArcCommand` | `arc/ThreePointArcCommand.ts` | **模式三** | `PointPicker` + `LineFactory` 预览 | 选起点 → 选终点（辅助线预览）→ 选弧上第三点预览圆弧并提交 |
| `CenterEllipseCommand` | `ellipse/EllipseCommand.ts` | **模式三** | `PointPicker` + `LineFactory` 预览 | 选中心 → 选长轴端点（辅助线预览）→ 选短轴点预览椭圆并提交 |
| `ThreePointEllipseCommand` | `ellipse/EllipseCommand.ts` | **模式三** | `PointPicker` + `LineFactory` 预览 | 选主轴两点（辅助线预览）→ 选第三点确定次轴预览椭圆并提交 |
| `CornerRectangleCommand` | `rect/RectangleCommand.ts` | **模式四** | `PointPicker` + `KeyboardGizmo` → `EditCornerRectangleCommand` | 选角点 1 → 选对角点 2（按 `Alt` 可热切换至 `CenterRectangleCommand`）→ 提交后自动入队编辑命令 |
| `CenterRectangleCommand` | `rect/RectangleCommand.ts` | **模式四** | `PointPicker` + `KeyboardGizmo` → `EditCenterRectangleCommand` | 选中心点 → 选角点（按 `Alt` 可热切换至 `CornerRectangleCommand`）→ 提交后自动入队编辑命令 |
| `ThreePointRectangleCommand` | `rect/RectangleCommand.ts` | **模式四** | `PointPicker` + `LineFactory` → `EditThreePointRectangleCommand` | 选边起点 → 选边终点（辅助线）→ 选宽度点预览矩形 → 提交后自动入队编辑命令 |
| `EditCenter/Corner/ThreePointRectangleCommand` | `rect/RectangleCommand.ts` | **模式五** | `RectangleDialog` + `EditRectangleGizmo` | 宽/长手柄与参数面板双向联动微调矩形尺寸，确认提交 |
| `PolygonCommand` | `polygon/PolygonCommand.ts` | **模式三** | `PointPicker` + `PolygonKeyboardGizmo` | 选中心点 → 选半径点预览正多边形（`Shift+滚轮` 实时增减边数、`V` 切内接/外切）并提交 |
| `SpiralCommand` | `spiral/SpiralCommand.ts` | **模式四** | `PointPicker` + `LineFactory` → `SpiralDialog` + `SpiralGizmo` | 先选轴线起点、终点与半径点定出螺旋线 → 再进入面板与 3D 手柄精调圈数/长度/半径/角度，确认提交 |
| `CharacterCurveCommand` | `character-curve/CharacterCurveCommand.ts` | **模式五**（纯 Dialog） | `CharacterCurveDialog` | 弹出参数方程对话框，编辑数学公式实时预览曲线，确认提交 |
| `BridgeCurvesCommand` | `curve/BridgeCurvesCommand.ts` | **模式四** | `BridgeCurvesDialog` + `PointPicker` | 打开桥接面板 → 依次捕捉两条曲线端点实时预览桥接曲线 → 调整张力/连续性后确认提交 |
| `JoinCurvesCommand` | `curve/JoinCurvesCommand.ts` | **模式一** | `JoinCurvesFactory` | 将当前选中的多条首尾相接曲线立即合并为连续轮廓 |
| `OffsetCurveCommand` | `curve/OffsetCurveCommand.ts` | **模式五** | `OffsetCurveGizmo` | 拖动偏移手柄实时预览曲线等距偏移，确认提交 |
| `MultilineCommand` | `curve/MultilineCommand.ts` | **模式五**（纯 Dialog） | `MultilineDialog` | 弹出多线参数面板调整间距/封口方式并实时预览，确认提交 |
| `TrimCommand` | `curve/TrimCommand.ts` | **模式六**（自循环） | `TrimDialog` + `ObjectPicker` | 弹出修剪提示 → 点击任意曲线交点分段即刻修剪提交，并自动重新入队 `TrimCommand` 支持连续修剪 |

---

### 5.3 三维基础实体与特征建模命令

| 命令名称 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `CornerBoxCommand` | `box/BoxCommand.ts` | **模式四**（含槽位） | `PointPicker` + `Keyboard` → `BoxDialog` + `EditBoxGizmo` + `ObjectPicker` | 选角点 1/2 预览底面（`Alt` 切 `CenterBox`）→ 选高度点（`Q/W/E/R` 切布尔模式）→ 进入面板/手柄微调长宽高与布尔目标体，确认提交 |
| `CenterBoxCommand` | `box/BoxCommand.ts` | **模式三** | `PointPicker` + `KeyboardGizmo` + `CenterRectangleFactory` | 选中心 → 选角点（`Alt` 切 `CornerBox`）→ 选高度点（支持 `Q/W/E/R` 即时布尔）直接提交 |
| `ThreePointBoxCommand` | `box/BoxCommand.ts` | **模式三** | `PointPicker` + `LineFactory` + `ThreePointRectangleFactory` + `KeyboardGizmo` | 依次选 3 点确定斜向底面矩形 → 选第 4 点拉伸高度（支持即时布尔）直接提交 |
| `CylinderCommand` | `cylinder/CylinderCommand.ts` | **模式四**（含槽位） | `PointPicker` + `CenterCircleFactory` + `Keyboard` → `EditCylinderDialog` + `Gizmo` + `ObjectPicker` | 选底面圆心与半径点 → 选高度点（支持即时布尔）→ 进入面板/手柄精调半径高度与目标体，确认提交 |
| `SphereCommand` | `sphere/SphereCommand.ts` | **模式三** | `PointPicker` + `PossiblyBooleanKeyboardGizmo` | 选球心 → 选半径点预览球体（支持 `Q/W/E/R` 即时布尔）直接提交 |
| `ExtrudeCommand` | `extrude/ExtrudeCommand.ts` | **模式六** | `ExtrudeGizmo` + `ExtrudeDialog` + `ObjectPicker` + 双 `KeyboardGizmo` + `PointPicker` | 基于选中面/区域/曲线并行启动拉伸手柄、面板与布尔/方向热键；支持选目标体布尔，按 `F`/`V` 用 `PointPicker` 指定自由拉伸方向或枢轴，确认提交 |
| `RevolutionCommand` | `evolution/RevolutionCommand.ts` | **模式四** | `RevolutionDialog` + `PointPicker` + `PhantomLineFactory` → `RevolutionGizmo` | 先选两点确定旋转轴（虚线预览）→ 再通过角度/壁厚手柄与面板联动微调旋转体，确认提交 |
| `PipeCommand` | `evolution/PipeCommand.ts` | **模式六** | `PipeDialog` + `PipeGizmo` + `ObjectPicker` + `KeyboardGizmo` | 基于选中路径曲线并行启动管径/壁厚/角度手柄与面板，支持 `prompt` 选目标体做布尔运算，确认提交 |
| `EvolutionCommand` | `evolution/EvolutionCommand.ts` | **模式六** | `EvolutionDialog` + 双 `ObjectPicker`（`prompt`） | 面板引导依次拾取“截面（区域/面）”与“扫掠路径曲线”，实时预览扫掠体并调参，确认提交 |
| `LoftCommand` | `loft/LoftCommand.ts` | **模式六** | `LoftDialog` + `MagnitudeGizmo` + `ObjectPicker`（`prompt`） | 基于多条截面曲线放样，支持面板 `prompt` 拾取引导脊线并拖动手柄调整壁厚，确认提交 |
| `BooleanCommand` | `boolean/BooleanCommand.ts` | **模式六** | `BooleanDialog` + `ObjectPicker`（目标/工具双槽位）+ `MoveGizmo` + `KeyboardGizmo` | 面板引导分别拾取“目标体”与“工具体”，支持 `Q/W/E` 切并/差/交及用 `MoveGizmo` 边移动工具体边实时预览布尔结果，确认提交 |
| `CutCommand` | `boolean/CutCommand.ts` | **模式六** | `CutDialog` + `CutGizmo` + `ObjectPicker`（目标/刀具双槽位） | 面板引导拾取“目标体”与“切割曲面/曲线”，支持手柄调参实时预览分割结果，确认提交 |
| `SlotCommand` | `hole/SlotCommand.ts` | **模式四** | `SlotDialog` + `PointPicker` | 打开槽孔面板 → 依次在实体表面选起止两点实时预览开槽 → 面板微调宽/深参数，确认提交 |

---

### 5.4 实体 / 曲面修改、倒角与删除命令

| 命令名称 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `FilletSolidCommand` | `fillet/FilletCommand.ts` | **模式七** | `FilletSolidGizmo` + `FilletDialog` + `ObjectPicker` + `Quasimode` + `PointPicker` + `KeyboardGizmo` | 拖拽手柄/面板调整圆角或倒角半径；按住 `Tab` 进入 `Quasimode` 动态增删倒角边；支持 `PointPicker` 添加变半径控制点，确认提交 |
| `ModifyFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式二** | 多态检测 + `enqueue()` | 检测选中面是否为圆角面：若是则入队 `RefilletFaceCommand`，否则入队 `OffsetFaceCommand` |
| `OffsetFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式七** | `OffsetFaceGizmo` + `OffsetFaceDialog` + `KeyboardGizmo` + `Quasimode` | 拖动手柄/面板推拉偏置选中面，同时支持按住 `Tab` 在 `Quasimode` 下动态增减偏移面，确认提交 |
| `RefilletFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式五** | `RefilletGizmo` | 拖动手柄实时重设已有圆角面的半径，确认提交 |
| `ActionFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式五** | `MoveGizmo` | 通过 3D 移动手柄直接平移选中面并重构相邻面，确认提交 |
| `PurifyFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式一** | `PurifyFaceFactory` | 立即移除选中的圆角面并恢复原始尖边 |
| `ExtensionShellCommand` | `extend/ExtensionCommand.ts` | **模式五** | `ExtensionShellDialog` + `ExtensionShellGizmo` | 拖动距离手柄与面板联动预览曲面片延伸，确认提交 |
| `ShellCommand` | `thin-solid/ShellCommand.ts` | **模式二** | 多态检测 + `enqueue()` | 选中实体/面时入队 `ThinSolidCommand`（抽壳），选中曲线时入队 `MultilineCommand` |
| `ThinSolidCommand` | `thin-solid/ShellCommand.ts` | **模式五** | `FilletMagnitudeGizmo` + `ThinSolidDialog` | 拖动壁厚手柄与面板联动预览实体抽壳，确认提交 |
| `DeleteCommand` | `delete/DeleteCommand.ts` | **模式二** | 多态检测 + `enqueue()` | 按选择集分发：圆角面 → `PurifyFace`；普通面 → `RemoveFace`；实体/曲线 → `RemoveItem`；控制点 → `RemoveControlPoint`；分组 → `RemoveGroup`；参考图 → `RemoveEmpty` |
| `RemoveItem` / `RemoveGroup` / `RemoveEmpty` / `RemoveControlPoint` / `RemoveFace` / `RemoveEdge` | `delete/DeleteCommand.ts` | **模式一** | 对应 Remove Factory | 立即执行对应拓扑或场景节点的删除操作并提交历史 |
| `SuppleFaceCommand` / `MergerFaceCommand` | `modifyface/ModifyFaceCommand.ts` | **模式一**（占位） | 无 | 当前为空实现占位命令 |

---

### 5.5 变换、镜像、阵列与放置命令

| 命令名称 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `MoveCommand` / `RotateCommand` / `ScaleCommand` | `translate/TranslateCommand.ts` | **模式二** | 多态检测 + `enqueue()` | 统一入口：按选中类型分发至 Face（`ActionFace`/`DraftSolid`）、Item（`Move/Rotate/ScaleItem`）、ControlPoint（`Move/Rotate/ScaleControlPoint`）或 Empty（`Move/Rotate/ScaleEmpty`） |
| `MoveItemCommand` / `MoveEmptyCommand` | `translate/TranslateCommand.ts` | **模式五** | `MoveGizmo` + `MoveDialog` + `MoveKeyboardGizmo` + 可选 `PointPicker` | 3D 三轴/平面手柄与面板联动平移；按 `V` 用 `PointPicker` 重选枢轴，按 `F` 切 `FreestyleMoveItemCommand` |
| `RotateItemCommand` / `RotateEmptyCommand` | `translate/TranslateCommand.ts` | **模式五** | `RotateGizmo` + `RotateDialog` + `RotateKeyboardGizmo` + 可选 `PointPicker` | 3D 轴环/屏幕环手柄与面板联动旋转；按 `V` 重选枢轴，按 `F` 切 `FreestyleRotateItemCommand`（详见第 2 节） |
| `ScaleItemCommand` / `ScaleEmptyCommand` | `translate/TranslateCommand.ts` | **模式五** | `ScaleGizmo` + `ScaleDialog` + `ScaleKeyboardGizmo` + 可选 `PointPicker` | 3D 缩放手柄与面板联动缩放；按 `V` 重选枢轴，按 `F` 切 `FreestyleItemScaleCommand` |
| `DraftSolidCommand` | `translate/TranslateCommand.ts` | **模式五** | `RotateGizmo` + `RotateKeyboardGizmo` + 可选 `PointPicker` | 以选中面质心为默认枢轴，拖动旋转手柄实时预览实体拔模；支持 `V` 重选枢轴与 `F` 切 `FreestyleDraftSolidCommand` |
| `FreestyleMoveItemCommand` / `FreestyleRotateItemCommand` / `FreestyleItemScaleCommand` / `FreestyleDraftSolidCommand` | `translate/FreestyleTranslateCommand.ts` | **模式三** | `PointPicker` + 辅助线预览（+ 可选 `Dialog`） | 通过 `PointPicker` 直接在空间选取基准点、参考点与目标点（两点定平移/缩放，三点定旋转角），实时预览并提交 |
| `DuplicateCommand` | `duplicate/DuplicateCommand.ts` | **模式二**（链式） | `CreateFaceFactory` / 复制 + `enqueue(MoveCommand)` | 立即原地复制选中实体/曲线/面，随后自动链式入队 `MoveCommand` 供用户直接拖离原位 |
| `MirrorCommand` | `mirror/MirrorCommand.ts` | **模式六** | `MirrorGizmo` + `MirrorDialog` + `ObjectPicker` + `MirrorKeyboardGizmo` | 拖拽对称面手柄或用 `ObjectPicker` 拾取参考平面实时预览镜像；按 `F` 切换至 `FreestyleMirrorCommand` |
| `FreestyleMirrorCommand` | `mirror/MirrorCommand.ts` | **模式三** | `MirrorDialog` + `PointPicker` + `PhantomLineFactory` | 通过 `PointPicker` 选两点画对称轴虚线实时预览镜像并提交 |
| `RadialArrayCommand` | `array/RadialArrayCommand.ts` | **模式六** | `RadialArrayDialog` + `ObjectPicker` + `PointPicker` + `ArrayKeyboardGizmo` | 面板引导拾取对象与阵列中心点，支持滚轮/热键实时增减副本数量与角度，确认提交 |
| `RectangularArrayCommand` | `array/RectangularArrayCommand.ts` | **模式六** | `RectangularArrayDialog` + `ObjectPicker` + 双 `PointPicker` + `ArrayKeyboardGizmo` | 面板引导拾取对象并依次选两个方向端点确定二维间距向量，支持滚轮/热键增减行列数，确认提交 |
| `PlaceCommand` | `place/PlaceCommand.ts` | **模式四** | `PointPicker` + `PlaceGizmo` + `PlaceKeyboardGizmo` | 先选源基准点与目标贴附点/法向（自动对齐表面坐标系），再通过手柄与热键旋转/缩放微调贴附姿态，确认提交 |

---

### 5.6 控制点与轮廓编辑命令

| 命令名称 | 源码位置 | 交互模式 | 核心原语 | 简要交互流程 |
| :--- | :--- | :--- | :--- | :--- |
| `ModifyContourCommand` | `modify_contour/ModifyContourCommand.ts` | **模式二** | 多态检测 + `enqueue()` | 按选中控制点集合分发至对应的控制点编辑命令 |
| `MoveControlPointCommand`（双版本：命令版 / 视口拖拽版） | `ModifyContourCommand.ts`、`ViewportMoveControlPointCommand.ts` | **模式五** | `MoveGizmo` + `MoveDialog` + `MoveKeyboardGizmo` | 通过 3D 移动手柄/面板或视口直接拖拽实时更新样条曲线控制点位置，确认提交 |
| `RotateControlPointCommand` / `ScaleControlPointCommand` | `modify_contour/ModifyContourCommand.ts` | **模式五** | `RotateGizmo` / `ScaleGizmo` + `Dialog` + `KeyboardGizmo` | 对选中的多个控制点执行绕枢轴旋转或缩放，实时预览曲线变形并支持切入自由模式 |
| `FreestyleMoveControlPointCommand` / `FreestyleRotateControlPointCommand` / `FreestyleScaleControlPointCommand` | `modify_contour/ModifyContourCommand.ts` | **模式三** | `PointPicker`（继承自 `AbstractFreestyle*Command`） | 使用 `PointPicker` 通过空间参考点自由平移、旋转或缩放控制点并提交 |
