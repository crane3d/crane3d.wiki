# 07. GUI 布局架构、Web Components 界面与快捷键引擎

> 核心源码：`src/index.html`, `src/css/index.css`, `src/components/*`, `src/startup/*`, `dot-crane3d/*`, `src/Menu.ts`  
> 布局方案参考：`docs/plans/gui.md` 与 `docs/plans/gui-layout.svg`

## 1. 全画幅 3D 视口 + 悬浮 HUD 架构

Crane3D 已彻底移除旧版弹性分屏容器（`crane3d-pane-axis` / `crane3d-pane-resize-handle`）与右侧 `crane3d-stats` 面板，采用**全画幅 3D 视口（`.gui-stage`）+ 无遮挡分层悬浮 HUD** 架构：

```text
body (src/index.html, 深色背景 #191919 防启动白屏)
 ├── <crane3d-titlebar>                # Row 1: 独立实色深灰顶栏 (40px, z-40)
 ├── .gui-stage (100vw × 100vh)
 │    └── <crane3d-viewport>           # 全画幅 3D WebGL 画布
 │         ├── .gui-top-stack (z-30)   # 顶部中央双层悬浮栈（避让左侧 Outliner 与右侧 ViewCube）
 │         │    ├── <crane3d-palette>          # Row 2: 单行水平创建命令工具条（子菜单向下展开）
 │         │    └── <crane3d-viewport-header>  # Row 3: 选择模式 + 居中构造平面胶囊 + 视图/渲染切换
 │         ├── <crane3d-dialog>        # z-40: 左下避让式命令参数对话框（位于 Outliner 右侧、Toolbar 上方）
 │         ├── <crane3d-toolbar>       # z-30: 底部居中可变长上下文命令栏
 │         ├── <crane3d-keybindings>   # z-20: 右下角当前可用快捷键提示
 │         └── <crane3d-snap-overlay>  # 3D 捕捉图标覆盖层
 ├── .gui-outliner-dock (z-20)         # 左侧透明大纲舱（从顶栏下占满到底，空白处鼠标透传）
 │    └── <crane3d-outliner>
 └── .gui-right-dock (z-20)            # 右侧固定半透明组合舱（位于 ViewCube 正下方）
      └── .gui-right-dock-card
           ├── .gui-snaps-section -> <crane3d-snaps>
           └── .gui-planes-section -> <crane3d-planes>
```

### 1.1 `pointer-events` 透传与 `z-index` 分层契约
* **空白区鼠标透传**：所有外层定位容器（`.gui-outliner-dock`、`.gui-top-stack`、`.gui-viewport-header-row`、`.gui-right-dock`、`.gui-keybindings-container`）均设置 `pointer-events: none`，仅内部交互卡片/按钮恢复 `pointer-events: auto`，确保 3D 视口空白区始终可直接旋转、平移与拾取。
* **层级顺序**：`Outliner / RightDock / Keybindings (20)` < `TopStack / Toolbar (30)` < `TitleBar / Dialog (40)` < `Dropdown Menu / Tooltip (50)`。
* **响应式断点 (`src/css/index.css`)**：在 `≤1279px`、`≤959px`、`≤759px` 宽度与 `≤639px`、`≤479px` 高度下，通过 CSS 变量动态收缩 `--gui-outliner-w`、`--gui-right-w`、`--gui-viewcube-size` 并自动折行 `Palette` / 隐藏 `Keybindings`，保证各窗口尺寸下零重叠、零遮挡。

## 2. 核心 HUD 组件设计 (`src/components/`)

### 2.1 实色标题栏、动态版本与下拉菜单 (`TitleBar.tsx`, `Menu.tsx`, `MenuManager.ts`, `src/Menu.ts`)
* **独立实色视觉区分**：`.gui-titlebar` 使用 `#121418` 实色背景、底部 1px 细边框与柔和阴影，与 3D 视口清晰分层；左侧文件/设置按钮垂直居中对齐。
* **文档标题、动态版本与未保存指示**：主窗口与 `document.title` 动态读取 `package.json` 的 `productName` 与 `version`；顶栏居中渲染 `.gui-titlebar-doc`（`pointer-events: none` 不阻挡 Electron `-webkit-app-region: drag` 窗口拖拽），监听 `editor.signals.documentChanged` 在打开、拖拽（`webUtils.getPathForFile`）、导入与备份恢复全路径持久化同步当前 `.crane` 文件名（无文件时显示 `Untitled`）、完整路径悬浮提示与 `#60a5fa` 未保存圆点（`.gui-titlebar-dirty`）。
* **点击型与右键型菜单分离**：
  * 所有 `.crane3d-menu` 显式声明 `-webkit-app-region: no-drag`，防止被 Electron 标题栏拖拽命中区劫持。
  * 标题栏 `trigger="onclick"` 菜单使用 `.crane3d-menu--click`，不再因 `mouseleave` 误关，支持再次点击切换、点击外部 `pointerdown` 关闭、按 `Escape` 关闭以及文件/设置菜单互斥切换。
  * 视口头部 `trigger="oncontextmenu"` 右键菜单保持原有 `mouseleave` 轻量化关闭体验。
* **诊断与故障排查菜单 (`Help`)**：集成 `Export Diagnostic Report...`（一键导出当前/崩溃会话诊断报告）、`Open Logs Folder`（打开按会话隔离的日志根目录）与 `Emergency clear backup`（紧急清空损坏备份），实现细节见 [`09-diagnostics-logging-and-crash-reporting.md`](Design-09-diagnostics-logging-and-crash-reporting)。

### 2.2 工具栏、创建面板与参数对话框
* **顶部水平创建面板 (`<crane3d-palette>`)**：横向排列曲线与实体创建按钮，支持 **`ButtonGroup` 长按向下展开**子菜单并在窗口边缘自动裁剪限位。
* **底部上下文工具栏 (`<crane3d-toolbar>`)**：实时分析 `SelectionDatabase` 选区（点/边/面/体/曲线），动态展示变换、扫掠、修改、布尔、阵列与删除按钮，居中随按钮数自适应伸缩。
* **命令参数对话框 (`<crane3d-dialog>`)**：固定于 `.gui-dialog-container`，自动避让左侧 `Outliner` 与底部 `Toolbar`，支持可变宽度与内部纵向滚动，包含 `Prompt.tsx` 步骤提示与 `NumberScrubber.tsx` 可拖拽数值微调器。

### 2.3 透明大纲视图与右侧组合舱
* **场景大纲 (`<crane3d-outliner>`)**：`FlattenOutline.ts` 按 `expandedGroups` 将场景树扁平化渲染；背景全透明，仅在悬停列表时显示微弱半透明底色并附文字阴影保证可读性，支持双击重命名、隐藏/锁定切换与打组。
* **右侧 Snaps + Planes 组合舱 (`.gui-right-dock-card`)**：位于右上角 ViewCube 下方，半透明毛玻璃卡片上下分区承载 `<crane3d-snaps>` 与 `<crane3d-planes>`；两者均阻止 `pointerdown` 冒泡至视口，防止命令执行期间调整捕捉或构造平面时误取消当前命令。

## 3. 快捷键引擎与用户配置 (`src/startup/ConfigFiles.ts` & `default-keymap.ts`)

### 3.1 用户配置目录 (`~/.crane3d/` & `dot-crane3d/`)
首次启动时 `ConfigFiles.create()` 自动将默认配置复制到 `~/.crane3d/`（JSON5 格式）：
* **`keymap.json`**：覆盖 `default-keymap.ts` 的自定义键位。
* **`theme.json`**：覆盖 `default-theme.js` 并注入 CSS 变量（`--viewport`、`--neutral-*`、`--accent-*`）。
* **`settings.json`**：应用偏好与轨道导航预设（`Default` / `Blender` / `Maya` / `Moi3D` / `3ds Max` / `Touchpad`）。

### 3.2 CSS 选择器级上下文快捷键 (`atom-keymap-crane3d`)
通过 DOM 属性与命令状态选择器实现上下文敏感绑定，`<crane3d-tooltip>` 实时查询 `KeymapManager` 渲染当前生效的快捷键徽标：

| 上下文选择器示例 | 按键示例 | 触发动作 |
| :--- | :--- | :--- |
| `body:not([gizmo])` | `g` / `r` / `s` / `e` / `b` / `q` | 移动 / 旋转 / 缩放 / 挤出 / 圆角 / 布尔 |
| `crane3d-viewport` | `1` / `2` / `3` / `4` / `Tab` | 切换控制点 / 边 / 面 / 实体 / 全选模式 |
| `[command='cylinder'] crane3d-viewport` | `q` / `w` / `e` / `d` / `f` | 命令激活期间切换布尔模式或聚焦高度/半径手柄 |
