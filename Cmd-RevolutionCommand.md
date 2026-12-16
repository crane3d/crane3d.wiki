# RevolutionCommand

## 1. 命令名称

- **命令类名**：`RevolutionCommand`
- **工具栏提示**：Revolve
- **源文件路径**：`src/commands/evolution/RevolutionCommand.ts`

## 2. 命令说明

### 功能概述

旋转成型（Revolve）命令：将选中的闭合平面区域（Region）、面（Face）或曲线绕指定旋转轴旋转指定角度，生成回转体实体或薄壁回转体。

### 适用对象与入口

- **适用对象**：平面区域（Region）、面（Face）或曲线（Curve）。
- **触发方式**：选中截面后从上下文建议菜单或命令面板启动。

### 操作步骤

1. 选中需要旋转的截面轮廓并启动旋转成型命令。
2. 在视口中点击两点定义旋转轴（可捕捉已有直线、边或坐标轴）。
3. 拖动旋转手柄或在 `RevolutionDialog` 中调整正反两侧旋转角度、薄壁厚度及拓扑类型。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Side 1` / `Side 2`：正向与反向旋转角度。
  - `Thickness 1` / `Thickness 2`：内外薄壁厚度（为 0 时生成实心体）。
  - `Topology`：`Sphere`（球形拓扑）或 `Torus`（环形拓扑）。
- **命令内快捷键**：`A` 调整旋转角度，`T` 调整薄壁厚度。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { PhantomLineFactory } from "../line/LineFactory";
import { RevolutionDialog } from "./RevolutionDialog";
import { RevolutionFactory } from "./RevolutionFactory";
import { RevolutionGizmo } from "./RevolutionGizmo";

const X = new THREE.Vector3(1, 0, 0);
const Y = new THREE.Vector3(0, 1, 0);
const Z = new THREE.Vector3(0, 0, 1);

export class RevolutionCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;
        const curves = [...editor.selection.selected.curves];
        const regions = [...editor.selection.selected.regions];
        const revolution = new RevolutionFactory(editor.db, editor.materials, editor.signals).resource(this);
        revolution.regions = regions;
        revolution.curves = curves;

        const dialog = new RevolutionDialog(revolution, editor.signals);
        const gizmo = new RevolutionGizmo(revolution, editor);

        dialog.execute(async (params) => {
            await revolution.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const pointPicker = new PointPicker(editor);
        const { point: p1 } = await pointPicker.execute().resource(this);
        revolution.origin = p1;

        const line = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
        line.p1 = p1;

        await pointPicker.execute(({ point: p2 }) => {
            line.p2 = p2;
            line.update();
            revolution.axis = p2.clone().sub(p1).normalize();
            revolution.update();
        }).resource(this);
        line.cancel();

        gizmo.quaternion.setFromUnitVectors(Z, revolution.axis);
        gizmo.position.copy(revolution.origin);
        gizmo.execute(params => {
            revolution.update();
            dialog.render();
        }).resource(this);

        await this.finished;

        const revolved = await revolution.commit();
        editor.selection.selected.add(revolved);
    }
}
```
