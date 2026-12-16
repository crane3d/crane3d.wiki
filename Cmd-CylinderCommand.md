# CylinderCommand

## 1. 命令名称

- **命令类名**：`CylinderCommand`
- **工具栏提示**：Cylinder
- **源文件路径**：`src/commands/cylinder/CylinderCommand.ts`

## 2. 命令说明

### 功能概述

通过指定底面圆心、半径和高度创建一个三维圆柱体实体，并支持创建后微调半径/高度以及与现有实体实时执行布尔运算。

### 适用对象与入口

- **适用对象**：无需预先选择对象；与已有实体相交时可实时切换布尔运算。
- **默认快捷键**：`Shift + X`。

### 操作步骤

1. 按 `Shift + X` 启动圆柱命令。
2. 点击确定底面圆心，移动光标并点击确定底面半径。
3. 沿轴向拖动并点击确定圆柱高度。
4. 通过 `EditCylinderDialog` 或视口 Gizmo 微调半径与高度，按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **对话框参数**：`Radius`（半径）、`Height`（高度）、`Select target bodies`（布尔目标体）。
- **命令内快捷键**：
  - `D`：调整高度（Height）；`F`：调整半径（Radius）。
  - `Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）。

## 3. 命令源代码

```ts
import { Z } from "../../util/Constants";
import * as THREE from "three";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import { SelectionMode } from "../../selection/SelectionModeSet";
import * as visual from "../../visual_model/VisualModel";
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { CenterCircleFactory } from '../circle/CircleFactory';
import { PossiblyBooleanCylinderFactory } from './CylinderFactory';
import { EditCylinderGizmo } from "./CylinderGizmo";
import { EditCylinderDialog } from "./EditCylinderDialog";

export class CylinderCommand extends Command {
    async execute(): Promise<void> {
        const cylinder = new PossiblyBooleanCylinderFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selection = this.editor.selection.selected;
        cylinder.targets = [...selection.solids];

        const dialog = new EditCylinderDialog(cylinder, this.editor.signals);
        const gizmo = new EditCylinderGizmo(cylinder, this.editor);

        const circle = new CenterCircleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        let pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'strong';
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1, info: { snap } } = await pointPicker.execute().resource(this);
        circle.center = p1;
        pointPicker.restrictToPlaneThroughPoint(p1, snap);

        const { point: p2 } = await pointPicker.execute(({ point: p2, info: { orientation } }) => {
            circle.point = p2;
            circle.orientation = orientation;
            circle.update();
        }).resource(this);
        circle.cancel();

        cylinder.p0 = p1;
        cylinder.p1 = p2;

        const keyboard = new PossiblyBooleanKeyboardGizmo("cylinder", this.editor);
        keyboard.prepare(cylinder).resource(this);

        pointPicker = new PointPicker(this.editor);
        pointPicker.addSnap(...snap.additionalSnapsFor(p1));
        pointPicker.addAxesAt(p1);
        await pointPicker.execute(({ point: p3 }) => {
            cylinder.p2 = p3;
            cylinder.update();
            keyboard.toggle(cylinder.isOverlapping);
        }).resource(this);

        dialog.execute(params => {
            gizmo.render(params);
            cylinder.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        dialog.prompt("Select target bodies", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.selection.selected.add(cylinder.targets);
            return objectPicker.execute(async delta => {
                const targets = [...objectPicker.selection.selected.solids];
                cylinder.targets = targets;
                await cylinder.update();
                keyboard.toggle(cylinder.isOverlapping);
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
        }, async () => {
            cylinder.targets = [];
            await cylinder.update();
            keyboard.toggle(cylinder.isOverlapping);
        });

        gizmo.quaternion.setFromUnitVectors(Z, cylinder.axis);
        gizmo.position.copy(cylinder.p0);
        gizmo.execute(async (params) => {
            dialog.render();
            await cylinder.update();
            keyboard.toggle(cylinder.isOverlapping);
        }).resource(this);

        await this.finished;

        const results = await cylinder.commit() as visual.Solid[];
        selection.add(results);
    }
}
```
