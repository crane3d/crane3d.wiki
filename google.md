# 云端无头 3D 渲染截图、录屏与视觉回归工具使用指南

本文档记录 Crane3D 在无硬件 GPU 的云端 Linux 环境（或 CI 环境）下，进行 **Three.js / WebGL 3D 视口截图、确定性视频录制以及像素级视觉回归对比** 所需工具的安装、原理与复用方式。

工具脚本位于 `tools/visual-regression/`：
- `tools/visual-regression/capture.cjs`：命令行入口，自动包装 `xvfb-run` 与 SwiftShader 无头 WebGL 参数启动 Electron。
- `tools/visual-regression/electron-runner.cjs`：Electron 主进程驱动脚本，内置本地静态 HTTP 服务加载 `.webpack/renderer`，执行固定相机/场景脚本、截取 PNG 并通过管道向 `ffmpeg` 输出确定性 MP4。
- `tools/visual-regression/compare.cjs`：基于项目内置 `canvas` 的像素级对比脚本，输出 `MAE`、`RMSE`、`MaxΔ`、超阈值差异像素占比、`comparison-report.json` 及差异热力图 PNG。

---

## 1. 环境依赖与安装

### 1.1 系统级依赖（Ubuntu / Debian Linux）

在无 GPU 的 Linux 云主机或容器中，需要 **Xvfb**（虚拟 X11 显示器）、**Mesa/SwiftShader**（软件 GL/Vulkan 后端）与 **ffmpeg**（视频编码）：

```bash
sudo apt-get update
sudo apt-get install -y \
  xvfb \
  ffmpeg \
  libgl1-mesa-dri \
  libglx-mesa0 \
  mesa-vulkan-drivers \
  libgbm1 \
  libnss3 \
  libatk1.0-0 \
  libatk-bridge2.0-0 \
  libcups2 \
  libdrm2 \
  libxkbcommon0 \
  libxcomposite1 \
  libxdamage1 \
  libxfixes3 \
  libxrandr2 \
  libasound2
```

验证系统工具已就绪：

```bash
which xvfb-run ffmpeg
ffmpeg -version | head -n 1
```

### 1.2 项目内 Node 依赖（零额外安装）

本工具集直接复用仓库现有 `devDependencies`，无需安装全局 `sharp` 或额外二进制包：
- `electron`（`^45.7.0`）：提供内置 Chromium + ANGLE/SwiftShader WebGL2 渲染与 `webContents.capturePage()` 截帧能力。
- `canvas`（`^3.2.5`）：用于 `compare.cjs` 读取 PNG RGBA 像素并生成差异热力图，跨 Linux/macOS/Windows 开箱即用。

### 1.3 前置构建要求

`electron-runner.cjs` 直接加载 `.webpack/renderer/main_window/index.html` 与编译好的 `smlib.node`。每次修改渲染进程源码后，运行采集前需先确保渲染产物为最新：

```bash
yarn ensure:smlib
yarn package   # 或重新生成 .webpack/renderer
```

---

## 2. 工作原理与关键参数

1. **虚拟显示与软件 WebGL2**：
   `capture.cjs` 在无 `DISPLAY` 的 Linux 环境下自动调用：
   ```bash
   xvfb-run -a -s "-screen 0 <W*dpr>x<H*dpr>x24" \
     electron \
       --no-sandbox \
       --disable-gpu-sandbox \
       --use-gl=angle \
       --use-angle=swiftshader \
       --enable-unsafe-swiftshader \
       --ignore-gpu-blocklist \
       --force-device-scale-factor=<dpr> \
       tools/visual-regression/electron-runner.cjs ...
   ```
   实测渲染后端为：`WebGL 2.0 (OpenGL ES 3.0 Chromium)` / `ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero)))`。
2. **内置静态 HTTP 服务**：
   Electron Forge 打包后的 `.webpack/renderer/main_window/index.html` 以绝对路径 `/main_window/index.js` 引用脚本，`file://` 协议无法解析。`electron-runner.cjs` 启动临时 `127.0.0.1` 随机端口 HTTP 服务托管 `.webpack/renderer`，确保 JS、CSS 与 `.exr`（MatCap / HDRI）资源全部正确加载。
3. **确定性逐帧录屏（优于实时 `x11grab`）**：
   软件渲染帧率会随 CPU 波动，因此不采用实时录屏，而是由脚本按固定角度步进相机 → 等待 2 帧 `requestAnimationFrame` → `capturePage().toPNG()` → 通过 `stdin` 管道送入 `ffmpeg`（`-f image2pipe -vcodec png -vf "pad=ceil(iw/2)*2:ceil(ih/2)*2" -c:v libx264 -crf 18 -pix_fmt yuv420p -movflags +faststart`），产出的 MP4 帧数精确、无掉帧且可跨版本逐帧对比。
4. **隔离的用户配置目录**：
   每次运行都会将 `app.setPath('userData', ...)` 与 `CRANE3D_LOG_DIR` 重定向至输出目录下的 `.electron-profile`，不会污染开发者本机 `~/.crane3d` 或触发历史备份恢复。

---

## 3. 常用命令速查

### 3.1 采集基线截图（`capture.cjs`，默认仅截屏，约 20 秒完成）

**采集全部 8 个标准回归场景（`dpr=1`，默认不录屏）**：
```bash
node tools/visual-regression/capture.cjs \
  --out .visual-regression/r140-dpr1 \
  --dpr 1
```

**如需额外录制环绕 MP4 视频（仅在制作文档演示视频时按需开启 `--video`）**：
```bash
node tools/visual-regression/capture.cjs \
  --out .visual-regression/demo-video \
  --dpr 1 \
  --video \
  --video-frames 90 \
  --video-fps 15
```

**采集 2x HiDPI 场景（验证 Retina / `ViewportNavigator` 物理像素定位）**：
```bash
node tools/visual-regression/capture.cjs \
  --out .visual-regression/r140-dpr2 \
  --dpr 2 \
  --scenes s1,s8
```

**常用参数说明**：

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--out <dir>` | `.visual-regression/run` | 输出目录（生成 PNG、MP4、`manifest.json`） |
| `--dpr <number>` | `1` | 强制 `devicePixelRatio`（如 `1`、`2`） |
| `--width <px>` / `--height <px>` | `1280` / `720` | 逻辑窗口尺寸 |
| `--scenes <list\|all>` | `all` | 逗号分隔的场景列表：`s1,s2,s3,s4,s5,s6,s7,s8` |
| `--video` | 关闭 | 按需开启 MP4 环绕视频录制（默认仅截屏，速度更快） |
| `--video-frames <n>` | `150` | 视频总帧数（例如 `90` 帧 @ `15` fps = 6 秒） |
| `--video-fps <n>` | `15` | 视频帧率 |
| `--sample-model <path>` | `resource/flying-red-crowned-crane.crane` | 用于 S3–S7 与环绕视频的 `.crane` 样例模型 |
| `--renderer-dir <path>` | `.webpack/renderer` | 自定义渲染产物目录 |

**内置 8 个标准回归场景**：
- `s1_default_empty.png`：默认空视口（背景色、`FloorHelper` 网格、三轴、右上角导航立方体）
- `s2_ortho_grid.png`：顶视正交模式（`OrthoModeGrid`）
- `s3_matcap_solids.png`：MatCap Normal 模式（`ceramic_dark.exr` + 实线边 `LineSegments2`）
- `s4_selection_hover_outline.png`：选中轮廓（黄）与悬停轮廓（白）`OutlinePass` 效果
- `s5_xray_phantom.png`：X-Ray 透视模式 + 布尔半透明红 Phantom 预览
- `s6_rendered_pbr.png`：Rendered PBR 模式（`studio_small_03_1k.exr` IBL + `MeshPhysicalMaterial`）
- `s7_gizmo_move.png`：`MoveCommand` 交互 Gizmo（三轴箭头/平面 + 底部操作面板）
- `s8_image_empty_navigator.png`：`ImageEmpty` 8 色条 + 灰度渐变测试图（验证 sRGB 色彩）与导航立方体

### 3.2 像素级对比与差异热力图（`compare.cjs`）

**1. 确定性自检（同一版本连续采集两次，要求 `MAE ≤ 0.05` 且 `Diff% ≤ 0.01%`）**：
```bash
node tools/visual-regression/compare.cjs \
  --baseline .visual-regression/r140-dpr1 \
  --candidate .visual-regression/r140-dpr1-check \
  --diff-out .visual-regression/r140-self-check-diff \
  --mode self-check
```

**2. 升级回归对比（例如 `r140` 基线 vs `r187` 升级后）**：
```bash
node tools/visual-regression/compare.cjs \
  --baseline .visual-regression/r140-dpr1 \
  --candidate .visual-regression/r187-dpr1 \
  --diff-out .visual-regression/r140-vs-r187-diff \
  --mode upgrade
```

输出的 `diff_*.png` 会将未超阈值的区域压暗为灰度背景，超阈值（默认单通道 `Δ > 5`）像素高亮为洋红色，便于肉眼 1 秒定位色差或 1px 偏移。同时生成 `comparison-report.json` 记录每张图的 `MAE`、`RMSE`、`maxDelta`、`diffPixelPct` 与通过状态。

---

## 4. 复用于软件官网截图与用户指南视频

除 Three.js 升级回归外，本工具集可直接复用于制作官网/文档高分辨率截图与操作演示视频：
1. **高分辨率官网静态图**：指定 `--dpr 2 --width 1440 --height 900 --sample-model <自定义.crane> --scenes s3,s6`，即可直接产出 `2880×1800` Retina 级无锯齿 PNG。
2. **软件指南演示视频**：在 `electron-runner.cjs` 中新增自定义场景或传入 `--video --video-frames 300 --video-fps 30` 并按需调整 `recordOrbitVideo` 相机轨迹，即可产出 30fps、10 秒 H.264 MP4，直接嵌入文档或站点。
3. **注意事项**：`.visual-regression/` 已加入 `.gitignore`，避免临时截图与大体积 MP4 误提交进主仓库；正式用于文档的成片请手动拷贝至 `docs/` 对应目录。

---

## 5. 常见问题与排查记录

| 现象 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| `ffmpeg` 编码 `yuv420p` 失败或阻塞 | 无边框窗口在 Xvfb 下偶尔返回奇数宽高（如 `1279×719`），`libx264` + `yuv420p` 要求偶数尺寸 | 已在 `electron-runner.cjs` 加入 `-vf "pad=ceil(iw/2)*2:ceil(ih/2)*2"`，并把 `ffmpeg` stdout 设为 `ignore` |
| 页面白屏/超时等待 `window.editor` | 直接 `loadFile` 加载 `.webpack/renderer/main_window/index.html` 时，`<script src="/main_window/index.js">` 解析失败 | 已改为内置临时 `127.0.0.1` HTTP 服务加载 |
| `manifest.json` 出现 `GL_INVALID_OPERATION: glTexStorage2D: Texture is immutable` | `r140` 下 `Viewport.tsx` 在 Linux 平台对 `samples: 4` 的 `WebGLRenderTarget` 附加 `FloatType` `DepthTexture` 触发的已知基线警告 | 已记录为 `r140` 基线特征，在 `r187` 升级 Phase 2 中重点验证并消除 |
| `DBus` 连接报错刷屏 | 无头容器内无系统 DBus 守护进程，Chromium 打印的常规日志 | 不影响 WebGL 渲染与截帧，可忽略 |
