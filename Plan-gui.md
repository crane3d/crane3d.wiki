# Crane3D 全画幅视口与悬浮 GUI 布局重构设计方案

![Crane3D GUI 布局示意图](https://raw.githubusercontent.com/crane3d/crane3d/master/docs/plans/gui-layout.svg)

---

## 1. 设计目标与核心决策

将 Crane3D 主界面从传统的三栏可拖拽分屏（`<crane3d-pane-axis>`）重构为 **100% 全画幅 3D 视口 + 固定不可缩放的透明/半透明贴边悬浮层**，彻底解决右侧面板遮挡与窄窗/矮窗碰撞问题：

1. **全画幅 3D 视口（`<crane3d-viewport>`）**：移除 `<crane3d-pane-axis>`、`<crane3d-pane>` 与 `<crane3d-pane-resize-handle>`，3D 画布铺满整个窗口（`position: fixed; inset: 0;`）。
2. **顶层 `TitleBar` 原样保留**：保留现有文件菜单、设置菜单与窗口控制按钮（Windows/Linux 最小化/最大化/关闭、macOS 交通灯避让），整条空白区域维持 Electron `drag` 窗口拖拽体验。
3. **顶部两层悬浮条（统一流式堆叠）**：
   - **第 2 层（`TitleBar` 下方）**：`<crane3d-palette>` 改为横向悬浮工具条（10 个曲线工具 + 4 个实体工具），`crane3d-button-group` 子菜单改为**向下展开**。
   - **第 3 层（`Palette` 下方）**：`<crane3d-viewport-header>`（左侧选择模式、居中施工平面/视图状态、右侧透视正交与渲染/显隐控制）整体下移一层，与 `Palette` 放在同一个纵向 Flex 容器中，确保任何缩放或换行下**永不互相重叠**。
4. **左侧透明 `<crane3d-outliner>`**：固定宽度、不可拖拽缩放，从 `TitleBar` 下方通顶到底（`top` 到 `bottom`）；外层容器 `pointer-events: none`，树条目与滚动内容 `pointer-events: auto`，下方空白区直接透传鼠标事件给 3D 视口旋转/框选。
5. **左下偏右可变宽 `<crane3d-dialog>`**：位于 `Outliner` 右侧、且**高于底部 `Toolbar`**，宽度随命令参数自由变化，纵向与 `Toolbar` 错层，彻底消除横向撞车。
6. **底部居中可变长 `<crane3d-toolbar>`**：保持底部居中（`left: 50%; transform: translateX(-50%)`），长度随选中图元上下文动态变化。
7. **右侧零冲突竖向堆栈**：右上角 WebGL `ViewCube`（向下避开 `TitleBar` 40px 高度），正下方固定放置**半透明毛玻璃 `Snaps` + `Planes` 组合窗口**（不可拖拽缩放、内部独立滚动），最底部保留 `<crane3d-keybindings>`。

---

## 2. 现有代码遮挡根因排查

在现有实现中，右侧面板与导航控件存在多处隐性遮挡与裁切问题，本次重构必须一并根治：

| 现象 | 源码根因 | 重构解法 |
| :--- | :--- | :--- |
| **右侧 `Snaps`/`Planes` 面板宽度异常或被挤压遮挡** | `src/index.html` L39 对右侧 `<crane3d-pane-axis>` 同时写了 `w-5 max-w-5`（`20px`）与 `style="flex-grow: 0.5;"`，依赖 Flex 伸缩勉强撑开；窄窗下极易被挤压裁切。 | 废弃 `<crane3d-pane-axis>`，改用固定显式宽度 CSS 变量 `--gui-right-w`（默认 `220px`）的独立悬浮 Dock。 |
| **右上角 `ViewCube` 顶部被 `TitleBar` 与窗口按钮遮挡** | `src/components/viewport/ViewportNavigator.ts` L125 与 L270 使用单一标量 `padding` 计算顶部与右侧边距（`offsetY = rect.top + padding`、`setViewport(width - dim - padding, height - dim - padding, ...)`）。全画幅视口下 `TitleBar`（`h-10` = `40px`, `z-30`）会直接盖住 `ViewCube` 上半截并拦截关闭按钮下方的点击。 | 将 `ViewportNavigatorGizmo` 的 `padding` 拆分为 `paddingRight`（`12px`）与 `paddingTop`（`44px`，大于 `TitleBar` 高度 `40px`），同步修改 WebGL `setViewport` 与 `onMouseUp` 射线命中偏移。 |
| **`ViewportHeader` 整行隐形拦截鼠标点击** | `src/components/viewport/ViewportHeader.tsx` L50 的外层 `<div class="flex absolute ... justify-between">` 未设置 `pointer-events-none`，导致左右两组按钮之间的透明空白带会阻挡 3D 视口拾取；且 L197 居中施工平面胶囊缺少 `-translate-x-1/2`。 | 外层容器强制 `pointer-events: none`，仅内部 `<ol>` 与胶囊节点设 `pointer-events: auto`；居中胶囊补齐 `-translate-x-1/2`。 |
| **`Palette` 子菜单写死向左展开** | `src/components/toolbar/Palette.tsx` L98-101 写死 `left: pos.left - actualWidth`，L22 默认 `tooltipPlacement = "left"`。移至顶部横向排列后会遮挡左侧按钮且缺少 `z-index`。 | 改为 `top: pos.bottom + 4` 向下展开，横向居中对齐按钮并做视口左右边界 `clamp`，子菜单设 `z-50`，tooltip 统一改为 `placement="bottom"`。 |

---

## 3. 统一 CSS 变量与层级架构（Single Source of Truth）

所有悬浮组件的坐标、避让间距、最大宽高均由 `:root` CSS 变量驱动，**杜绝在各 TSX 组件中散落写死像素值**。

### 3.1 Z-Index 分层约定

| 层级 | z-index | 对应组件 | 说明 |
| :--- | :---: | :--- | :--- |
| 画布底层 | `0` | `<crane3d-viewport>`（WebGL Canvas + ViewCube） | 全屏铺满 |
| 悬浮只读/轻交互层 | `20` | `<crane3d-outliner>`、`<crane3d-keybindings>`、右侧 `Snaps/Planes` Dock | 不遮挡活动命令与下拉菜单 |
| 常驻工具栏层 | `30` | 顶部 `Palette` + `ViewportHeader` 容器、底部 `<crane3d-toolbar>` | 建模高频操作条 |
| 顶栏与活动对话框层 | `40` | `<crane3d-titlebar>`、`<crane3d-dialog>` | 保证窗口控制与当前命令参数最高可见 |
| 弹出浮层 | `50` | `.crane3d-menu`、`crane3d-button-group` 子菜单、`.tooltip`、`.axis-helper` | 始终浮于所有面板之上 |

### 3.2 完整布局与响应式 CSS 代码（写入 `src/css/index.css`）

```css
/* ==========================================================================
 * Crane3D Full-Bleed Viewport & Floating HUD Layout System
 * ========================================================================== */
:root {
    --gui-edge: 8px;
    --gui-gap: 8px;

    /* 顶部区域 */
    --gui-titlebar-h: 40px;
    --gui-content-top: 48px;         /* TitleBar (40px) + 8px */

    /* 左侧 Outliner */
    --gui-outliner-w: 224px;

    /* 右侧 ViewCube + Snaps/Planes Dock */
    --gui-right-w: 220px;
    --gui-viewcube-size: 100px;
    --gui-viewcube-top: 44px;        /* 避开 TitleBar 40px */
    --gui-right-panel-top: 156px;    /* ViewCube(44 + 100) + 12px 间距 */

    /* 底部 Toolbar & Keybindings */
    --gui-toolbar-h: 40px;
    --gui-dialog-bottom: 58px;       /* 高于底部 Toolbar (8 + 40 + 10) */
    --gui-keybindings-clear: 52px;   /* 右侧面板底部避开 Keybindings */

    /* 中央悬浮安全区左右边界（自动避开左右两列） */
    --gui-center-left: calc(var(--gui-edge) + var(--gui-outliner-w) + var(--gui-gap));
    --gui-center-right: calc(var(--gui-edge) + var(--gui-right-w) + var(--gui-gap));
}

/* 1. 全画幅 3D 视口容器 */
.gui-stage {
    position: fixed;
    inset: 0;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
}

crane3d-viewport {
    position: absolute;
    inset: 0;
    display: block;
    width: 100%;
    height: 100%;
    overflow: clip;
}

/* 2. 左侧透明 Outliner（占满左侧到底，空白区鼠标透传） */
.gui-outliner-dock {
    position: fixed;
    top: var(--gui-content-top);
    left: var(--gui-edge);
    bottom: var(--gui-edge);
    width: var(--gui-outliner-w);
    z-index: 20;
    pointer-events: none;
    display: flex;
    flex-direction: column;
}

.gui-outliner-dock crane3d-outliner {
    display: flex;
    flex-direction: column;
    max-height: 100%;
    width: 100%;
    background: transparent;
    pointer-events: none;
}

/* 仅标题与树列表区捕获鼠标事件，下方空白处透传给 3D 画布 */
.gui-outliner-header,
.gui-outliner-list {
    pointer-events: auto;
}

.gui-outliner-list {
    overflow-y: auto;
    min-height: 0;
    border-radius: 8px;
    transition: background-color 150ms ease;
}

/* 鼠标悬停滚动时微微衬底，确保浅色高亮模型前文字可读 */
.gui-outliner-list:hover {
    background-color: rgba(23, 23, 23, 0.32);
}

.gui-outliner-dock text,
.gui-outliner-dock h1,
.gui-outliner-dock crane3d-outliner-item {
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.75);
}

/* 3. 顶部中央双层悬浮栈（Row 2: Palette -> Row 3: ViewportHeader） */
.gui-top-stack {
    position: fixed;
    top: var(--gui-content-top);
    left: var(--gui-center-left);
    right: calc(var(--gui-edge) + var(--gui-viewcube-size) + 24px);
    z-index: 30;
    pointer-events: none;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--gui-gap);
}

.gui-palette-bar {
    pointer-events: auto;
    display: flex;
    flex-direction: row;
    flex-wrap: nowrap;
    align-items: center;
    gap: 8px;
    max-width: 100%;
    overflow-x: auto;
    padding: 2px;
}

.gui-viewport-header-row {
    width: 100%;
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    pointer-events: none;
    position: relative;
}

.gui-viewport-header-row > * {
    pointer-events: auto;
}

/* 4. 右侧固定半透明 Snaps + Planes 组合窗口（位于 ViewCube 正下方） */
.gui-right-dock {
    position: fixed;
    top: var(--gui-right-panel-top);
    right: var(--gui-edge);
    bottom: var(--gui-keybindings-clear);
    width: var(--gui-right-w);
    z-index: 20;
    pointer-events: none;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
}

.gui-right-dock-card {
    pointer-events: auto;
    display: flex;
    flex-direction: column;
    max-height: 100%;
    width: 100%;
    border-radius: 10px;
    background-color: rgba(24, 24, 27, 0.72);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(115, 115, 115, 0.28);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    overflow: hidden;
}

.gui-snaps-section {
    flex: 0 1 auto;
    max-height: 52%;
    overflow-y: auto;
    border-bottom: 1px solid rgba(115, 115, 115, 0.22);
}

.gui-planes-section {
    flex: 1 1 auto;
    min-height: 72px;
    overflow-y: auto;
}

/* 5. 左下偏右可变宽命令参数对话框（避让 Outliner 且高于 Toolbar） */
.gui-dialog-container {
    position: fixed;
    left: var(--gui-center-left);
    bottom: var(--gui-dialog-bottom);
    z-index: 40;
    width: auto;
    min-width: 260px;
    max-width: calc(100vw - var(--gui-center-left) - var(--gui-center-right) - 8px);
    max-height: calc(100vh - 160px - var(--gui-dialog-bottom));
    overflow-y: auto;
    border-radius: 8px;
}

/* 6. 底部居中可变长 Toolbar */
.gui-toolbar-container {
    position: fixed;
    bottom: var(--gui-edge);
    left: 50%;
    transform: translateX(-50%);
    z-index: 30;
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 8px;
    max-width: calc(100vw - var(--gui-center-left) - 16px);
    overflow-x: auto;
}

/* 7. 右下角 Keybindings */
.gui-keybindings-container {
    position: fixed;
    right: 12px;
    bottom: 10px;
    z-index: 20;
    pointer-events: none;
}

/* Palette 按钮组角标：横向排列时移至右下角提示向下展开 */
crane3d-palette crane3d-button-group::before {
    content: "";
    position: absolute;
    bottom: 2px;
    right: 2px;
    left: auto;
    width: 0;
    height: 0;
    transform: none;
    background: transparent;
    border-style: solid;
    border-width: 0 0 6px 6px;
    border-color: transparent transparent rgba(163, 163, 163, 0.85) transparent;
}
```

---

## 4. 各种窗口缩放场景（Responsive Matrix）

针对窗口横向拉窄、纵向压矮、以及高 DPI / 极小窗口场景，通过 `@media` 断点动态调整 CSS 变量与面板状态，保证所有组件不重叠、不丢失操作入口：

```css
/* 场景 A：中等窄窗（960px ~ 1279px）—— 适度收窄左右悬浮列，保持全部控件单行展开 */
@media (max-width: 1279px) {
    :root {
        --gui-outliner-w: 196px;
        --gui-right-w: 196px;
    }

    .gui-palette-bar crane3d-command > div {
        padding: 6px;
    }
}

/* 场景 B：较窄窗口（760px ~ 959px）—— 压缩边栏、底部 Toolbar 居中偏右避开 Outliner */
@media (max-width: 959px) {
    :root {
        --gui-outliner-w: 172px;
        --gui-right-w: 176px;
    }

    /* Palette 允许紧凑换行，因在 flex-col 容器内，ViewportHeader 会自动顺延下移不重叠 */
    .gui-palette-bar {
        flex-wrap: wrap;
        justify-content: center;
        overflow-x: visible;
    }

    /* 隐藏右下快捷键文字提示，避免与长 Toolbar 碰撞 */
    .gui-keybindings-container {
        display: none;
    }

    :root {
        --gui-keybindings-clear: 12px;
    }
}

/* 场景 C：极窄窗口（< 760px）—— Toolbar 右移避让左侧 Outliner，Dialog 占满剩余中间宽度 */
@media (max-width: 759px) {
    :root {
        --gui-outliner-w: 152px;
        --gui-right-w: 160px;
    }

    .gui-toolbar-container {
        left: var(--gui-center-left);
        transform: none;
        max-width: calc(100vw - var(--gui-center-left) - var(--gui-edge));
    }

    .gui-dialog-container {
        min-width: 220px;
        max-width: calc(100vw - var(--gui-center-left) - var(--gui-edge));
    }
}

/* 场景 D：矮窗口（height < 640px）—— 压缩顶部间隙、右侧 Snaps/Planes 强化内部滚动 */
@media (max-height: 639px) {
    :root {
        --gui-gap: 4px;
        --gui-viewcube-size: 84px;
        --gui-right-panel-top: 136px;
        --gui-dialog-bottom: 50px;
    }

    .gui-snaps-section {
        max-height: 46%;
    }

    .gui-dialog-container {
        max-height: calc(100vh - 132px - var(--gui-dialog-bottom));
    }
}

/* 场景 E：极矮窗口（height < 480px）—— 隐藏 Keybindings，优先保障建模对话框与 Snaps/Planes */
@media (max-height: 479px) {
    .gui-keybindings-container {
        display: none;
    }

    :root {
        --gui-keybindings-clear: 8px;
    }
}
```

### 缩放状态行为汇总

| 窗口状态 | `Outliner`（左） | `Palette` + `ViewportHeader`（顶） | `Dialog`（左下偏右） | `Toolbar`（底中） | `ViewCube` + `Snaps/Planes`（右） | `Keybindings`（右下） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **标准桌面 (`≥1280×720`)** | 宽 `224px` 透明到底 | 单行居中 + 下移一行对齐 | 避让 Outliner，高于 Toolbar，自由宽 | 居中可变长 | ViewCube 避开 TitleBar；下方 `220px` 半透明固定卡 | 正常显示 |
| **中等窄窗 (`960–1279px`)** | 缩至 `196px` | `Palette` 图标内边距微缩保持单行 | `max-width` 自动贴合中间安全区 | 居中可变长 | 缩至 `196px`，无遮挡 | 正常显示 |
| **较窄窗 (`760–959px`)** | 缩至 `172px` | `Palette` 自动折行，`ViewportHeader` 自动顺延下移 | 自由宽，不越界 | 居中，超宽横向滚动 | 缩至 `176px`，底部延伸到底 | 自动隐藏防碰撞 |
| **极窄窗 (`<760px`)** | 缩至 `152px` | 折行居中 | 占满 Outliner 右侧可用区 | 锚定至 Outliner 右侧防左溢 | 缩至 `160px` | 自动隐藏 |
| **矮窗 (`height < 640px`)** | 纵向内部滚动 | 缩小行间距 `4px` | `max-height` 限制并内部滚动 | 保持底边 `8px` | ViewCube 缩至 `84px`，`Snaps`/`Planes` 双区独立滚动 | `<480px` 自动隐藏 |

---

## 5. 具体文件改造实施清单

按模块拆分实施顺序，每个改动边界清晰、易于单步回归验证：

1. **`src/index.html`（DOM 扁平化）**
   - 删除 `<crane3d-pane-axis>`、`<crane3d-pane>`、`<crane3d-pane-resize-handle>`。
   - 结构精简为：
     ```html
     <body class="h-screen w-screen overflow-hidden bg-neutral-900">
         <crane3d-titlebar></crane3d-titlebar>
         <div class="gui-stage">
             <crane3d-viewport view="3d">
                 <div class="gui-top-stack">
                     <crane3d-palette></crane3d-palette>
                     <crane3d-viewport-header></crane3d-viewport-header>
                 </div>
                 <crane3d-toolbar></crane3d-toolbar>
                 <crane3d-keybindings></crane3d-keybindings>
                 <crane3d-dialog></crane3d-dialog>
                 <crane3d-snap-overlay></crane3d-snap-overlay>
             </crane3d-viewport>

             <aside class="gui-outliner-dock">
                 <crane3d-outliner></crane3d-outliner>
             </aside>

             <aside class="gui-right-dock">
                 <div class="gui-right-dock-card">
                     <div class="gui-snaps-section"><crane3d-snaps></crane3d-snaps></div>
                     <div class="gui-planes-section"><crane3d-planes></crane3d-planes></div>
                 </div>
             </aside>
         </div>
     </body>
     ```
2. **`src/components/viewport/ViewportNavigator.ts`（彻底解决 ViewCube 被 TitleBar 遮挡）**
   - 给 `ViewportNavigatorGizmo` 增加 `paddingTop`（默认 `44`，可通过构造参数传入）与 `paddingRight`（沿用原 `padding`）。
   - 修改 `onMouseUp`：`const offsetY = rect.top + paddingTop;`。
   - 修改 `ViewportNavigatorPass.render`：`renderer.setViewport(width - dim - paddingRight, height - dim - paddingTop, dim, dim);`。
   - 确认点击 X/Y/Z 轴与立方体各面命中精度 100% 对齐。
3. **`src/components/toolbar/Palette.tsx`（横向工具条 + 子菜单向下展开）**
   - 外层容器改为 `.gui-palette-bar`（两个 `<section>` 均改为 `flex-row space-x-0.5`，圆角由 `first:rounded-t last:rounded-b` 改为 `first:rounded-l last:rounded-r`）。
   - `CommandButton._tooltipPlacement` 默认值从 `"left"` 改为 `"bottom"`。
   - `ButtonGroup.render()` 展开子菜单时：
     - `submenu.className = 'flex fixed z-50 flex-col p-1 space-y-0.5 rounded bg-neutral-900/90 backdrop-blur-md shadow-xl';`
     - `top = pos.bottom + 4`、`left = Math.max(8, Math.min(pos.left + pos.width / 2 - actualWidth / 2, window.innerWidth - actualWidth - 8))`。
4. **`src/components/viewport/ViewportHeader.tsx`（流式下移 + 透传修复）**
   - 移除原本的 `absolute top-2 right-2 left-2 mr-32`，改用 `.gui-viewport-header-row` 自然排布在 `.gui-top-stack` 内。
   - 居中施工平面胶囊保留在 `.gui-viewport-header-row` 中间或 `left-1/2 -translate-x-1/2`，避免压住两侧按钮。
5. **`src/components/outliner/Outliner.tsx`（透明与鼠标透传）**
   - 标题栏加 `.gui-outliner-header`，列表容器加 `.gui-outliner-list`，移除任何阻挡 3D 视口的不透明背景类。
6. **`src/components/dialog/Dialog.tsx`、`src/components/toolbar/Toolbar.tsx`、`src/components/viewport/Keybindings.tsx`**
   - `Dialog.tsx`：移除固定 `w-96 bottom-2 left-2`，改用 `.gui-dialog-container`（支持可变宽度、高于 Toolbar、防溢出滚动）。
   - `Toolbar.tsx`：外层改用 `.gui-toolbar-container`。
   - `Keybindings.tsx`：外层改用 `.gui-keybindings-container`。
7. **`src/components/snaps/Snaps.tsx` 与 `src/components/planes/Planes.tsx`**
   - 适当收紧内边距（`p-4` → `p-2.5`）以匹配 `220px` 半透明固定卡片的视觉密度。
   - 保持点击事件阻止向视口冒泡，确保建模命令执行中可随时切换吸附和施工平面。
8. **保留 `src/components/pane/` 或按需清理**
   - `Viewport.tsx` 中对 `pane?.signals?.flexScaleChanged` 已有可选链保护，移除 `index.html` 里的 `<crane3d-pane>` 后无需修改视口 resize 机制；待新布局验证稳定后可决定是否删除 `src/components/pane/`。

---

## 6. 验证清单

- [ ] `yarn tsc --noEmit` 零类型错误、`yarn test` 全量单测通过。
- [ ] 在 `1920×1080`、`1280×720`、`900×640`、`700×500` 四种窗口尺寸下手动拖拽缩放，验证无组件重叠、无按钮裁切。
- [ ] 验证右上角 `ViewCube` 在 Windows/macOS 下均完整露出于 `TitleBar` 下方且 6 面 + XYZ 轴点击命中准确。
- [ ] 验证左侧 `Outliner` 下方空白区鼠标拖拽可直接旋转 3D 视口、不吞事件；条目区点击/滚轮正常。
- [ ] 验证激活 `Fillet` / `Extrude` / `Loft` 等不同宽度命令对话框时，`Dialog` 位于 `Outliner` 右侧且高于 `Toolbar`，不遮挡居中工具条。
- [ ] 验证顶部横向 `Palette` 长按/拖拽 `Circle`、`Rectangle`、`Box` 等按钮组时子菜单向下正常展开，且窗口边缘不裁切。
- [ ] 验证 `PointPicker` 拾点过程中点击右侧半透明 `Snaps` / `Planes` 面板可实时生效且不中断当前命令。
