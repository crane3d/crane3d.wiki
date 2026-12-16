# 6. 场景管理、材质、文件格式与快捷键

Crane3D 提供完整的场景组织、PBR 材质编辑、参考图导入、原生文档持久化及多格式 CAD/网格交换能力。

## 场景大纲（Outliner）、分组与可见性

- **树形层级管理**：大纲视图统一展示场景中的分组（Group）、实体（Solid）、曲线（Curve）与参考图（Empty），支持点击选择、重命名与可见性切换。
- **分组与解组**：选中多个对象后按 `Ctrl + G` 创建分组（`command:group-selected`），按 `Alt + G` 取消分组（`command:ungroup-selected`）。
- **快速隐藏与隔离**：
  - `H`：隐藏当前选中对象（`command:hide-selected`）；
  - `Shift + H`：隐藏未选中对象（隔离当前选中对象，`command:hide-unselected`）；
  - `Ctrl + H`：反转隐藏状态（`command:invert-hidden`）；
  - `Alt + H`：取消隐藏全部对象（`command:unhide-all`）。
- **撤销、重做与剪贴板**：支持基于状态快照的完整撤销（`Ctrl/Cmd + Z`）、重做（`Ctrl/Cmd + Shift + Z`）、重复上一命令（`Shift + R`）以及对象复制粘贴（`Ctrl/Cmd + C` / `V`）。

## PBR 物理材质系统

选中实体后按 `M`（`command:set-material`）打开 `MaterialDialog` 赋予或编辑材质，按 `Alt + M`（`command:remove-material`）移除材质。支持 18 项物理着色与显示属性：

- **基础光学属性**：颜色（`Color`）、金属度（`Metalness`）、粗糙度（`Roughness`）、折射率（`IOR`）、不透明度（`Opacity`）。
- **清漆与光泽**：清漆层（`Clearcoat`、`Clearcoat Roughness`）、织物光泽（`Sheen`、`Sheen roughness`、`Sheen color`）、高光反射（`Specular intensity`、`Specular color`）。
- **透射与深度控制**：透射率（`Transmission`）、透射厚度（`Thickness`）以及渲染深度模式（`Depth`：`Normal` / `Front` / `Behind`，便于参考图或线框覆盖显示）。

## 参考图导入（Reference Images）

- 支持直接导入 `.png`、`.jpg`、`.jpeg` 格式图片作为三维场景中的参考图（Empty 对象）。
- 导入的参考图会自动贴合当前构造平面放置，可像普通对象一样进行移动（`G`）、旋转（`R`）、缩放（`S`）、复制（`Shift + D`）、隐藏或调整不透明度，辅助三视图临摹与工业造型建模。

## 文件持久化与导入导出格式

Crane3D 通过 `ImporterExporter` 与外部转换工具 `crane-cad-converter` 提供以下文件格式支持：

| 格式 | 后缀 | 支持操作 | 说明 |
| :--- | :--- | :--- | :--- |
| **Crane3D 原生工程** | `.crane` | 打开 / 保存（`Ctrl/Cmd + O`、`Ctrl/Cmd + Shift + S`） | 采用 Chunkifier v2 格式（JSON 场景元信息 + 二进制 SMLib 几何载荷），完整保留实体、曲线、分组、材质与参考图 |
| **SMLib 原生几何** | `.smb` | 导入 / 导出 | SMLib 几何内核原生二进制 B-Rep / NURBS 序列化格式 |
| **STEP 工业交换格式** | `.stp` / `.step` | 导入 / 导出 | 通过独立进程 `crane-cad-converter` 与 `.smb` 双向转换，支持与其他机械 CAD 软件交换精确 B-Rep 实体 |
| **IGES 曲面交换格式** | `.igs` / `.iges` | 导入 / 导出 | 通过 `crane-cad-converter` 双向转换 |
| **Wavefront OBJ** | `.obj` | 导出 | 将 SMLib 实体按细分精度三角化导出为带法线与面分组的 OBJ 网格 |
| **二进制 STL** | `.stl` | 导出 | 将实体三角化导出为标准二进制 STL，适用于 3D 打印切片 |
| **参考图像** | `.png` / `.jpg` / `.jpeg` | 导入 | 作为可变换的参考图对象载入当前构造平面 |

> 导出三角网格（OBJ / STL）时，配套的 `ExportDialog` 支持配置弦高公差（`Sag`）、角度公差（`Angle`）、最大边长（`length`）及单面最大三角形数（`Max Count`），便于在文件体积与曲面精细度之间平衡。

## 快捷键与命令系统

- **上下文敏感键位引擎**：基于自研 `atom-keymap-crane3d` 实现 CSS 选择器风格的键位作用域匹配（如 `[command='extrude'] crane3d-viewport`），同一按键在不同命令激活期间承担最符合直觉的功能（例如 `Q/W/E/R` 在布尔/拉伸/基本体期间切换布尔模式）。
- **准模式（Quasimode）**：在命令执行期间按住 `Tab`（`command:quasimode:start` / `stop`）可临时调整选择集或视图，松开即回到当前命令流程。
- **确认与取消**：任意交互式命令均支持 `Enter` 或鼠标右键（`mouse2`）确认提交，`Esc` 取消并回滚预览。
