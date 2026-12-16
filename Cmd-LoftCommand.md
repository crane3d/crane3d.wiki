# LoftCommand

## 1. 命令名称

- **命令类名**：`LoftCommand`
- **工具栏提示**：Loft
- **源文件路径**：`src/commands/loft/LoftCommand.ts`

## 2. 命令说明

### 功能概述

放样命令：在两条或多条截面曲线之间生成平滑过渡的曲面或实体，可选指定一条引导脊线（Spine）控制放样走向，并支持闭合放样与薄壁厚度设置。

### 适用对象与入口

- **适用对象**：两条或多条曲线（Curve）；可选额外拾取一条曲线作为引导脊线（Spine）。
- **默认快捷键**：`L`。

### 操作步骤

1. 按截面顺序选中两条或多条曲线，按 `L` 启动放样命令。
2. 视口立即预览放样曲面/实体，同时弹出 `LoftDialog` 与厚度调节手柄。
3. 可在对话框中点击 `Select spine` 添加引导脊线，勾选 `Closed` 使首尾截面闭环相连，或设置薄壁厚度。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Select spine`：选择引导脊线曲线。
  - `Thickness`（`thickness1` / `thickness2`）：薄壁放样厚度。
  - `Closed`：首尾闭合放样。
- **命令内快捷键**：`T` 调节壁厚（`gizmo:loft:thickness`）。
- **说明**：当前版本不支持 Plasticity 的“边到边放样（Loft Edges）”以及 G1/G2 截面切向张力滑块。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { Mode } from "../../command/AbstractGizmo";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { MagnitudeGizmo } from "../extrude/ExtrudeGizmo";
import { LoftDialog } from "./LoftDialog";
import LoftFactory from "./LoftFactory";

export class LoftCommand extends Command {
    async execute(): Promise<void> {
        const curves = [...this.editor.selection.selected.curves];
        const loft = new LoftFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        loft.curves = curves;

        const gizmo = new MagnitudeGizmo("loft:thickness", this.editor);
        const dialog = new LoftDialog(loft, this.editor.signals);

        dialog.execute(async (params) => {
            await loft.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        GetSpine: {
            dialog.prompt("Select spine", () => {
                const objectPicker = new ObjectPicker(this.editor);
                return objectPicker.execute(delta => {
                    const spine = objectPicker.selection.selected.curves.first;
                    loft.spine = spine;
                    loft.update();
                }, 1, 1, SelectionMode.Curve).resource(this);
            });
        }

        await loft.update();

        const spine = loft.info;
        const { point, Z } = spine[0];
        gizmo.position.copy(point);
        gizmo.quaternion.setFromUnitVectors(new THREE.Vector3(0, 0, 1), Z);
        await gizmo.execute(async thickness => {
            loft.thickness = thickness;
            dialog.render();
            loft.update();
        }, Mode.Persistent).resource(this);

        await loft.commit();
    }
}
```
