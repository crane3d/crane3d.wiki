# CornerBoxCommand

## 1. 命令名称

- **命令类名**：`CornerBoxCommand`
- **工具栏提示**：Corner box
- **源文件路径**：`src/commands/box/BoxCommand.ts`

## 2. 命令说明

### 功能概述

通过依次指定底面两个对角点和高度创建一个三维长方体实体，支持创建后用对话框与手柄微调尺寸，以及实时与场景实体执行布尔运算。

### 适用对象与入口

- **适用对象**：无需预先选择对象；与已有实体相交时可实时切换布尔运算。
- **默认快捷键**：`Shift + C`。

### 操作步骤

1. 按 `Shift + C` 启动角点长方体命令。
2. 点击确定底面第一个角点，再点击确定对角点（按 `Alt` 可切换角点/中心模式）。
3. 沿高度方向拖动并点击确定高度，随后可通过 `BoxDialog` 与 `EditBoxGizmo` 微调长宽高或切换布尔目标体。
4. 按 `Enter` 或右键确认生成。

### 当前支持的参数与快捷键

- **对话框参数**：`Width`（宽）、`Length`（长）、`Height`（高）、`Select target bodies`（重新选择布尔目标体）。
- **尺寸快捷键**：`D`（宽）、`F`（长）、`H`（高）。
- **实时布尔快捷键**：`Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { PointPicker, PointResult } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { PossiblyBooleanCenterBoxFactory, PossiblyBooleanCornerBoxFactory, PossiblyBooleanThreePointBoxFactory } from './BoxFactory';
import LineFactory from '../line/LineFactory';
import { CenterRectangleFactory, CornerRectangleFactory, ThreePointRectangleFactory } from '../rect/RectangleFactory';
import { EditBoxGizmo } from "./BoxGizmo";
import { BoxDialog } from "./BoxDialog";
import { ObjectPicker } from "../../command/ObjectPicker";
import { RectangleModeKeyboardGizmo } from "../rect/RectangleModeKeyboardGizmo";
import { SelectionMode } from "../../selection/SelectionModeSet";

export class CornerBoxCommand extends Command {
    pr1?: PointResult;
    pr2?: PointResult;

    async execute(): Promise<void> {
        const box = new PossiblyBooleanCornerBoxFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selection = this.editor.selection.selected;
        box.targets = [...selection.solids];
        let { pr1, pr2 } = this;

        const dialog = new BoxDialog(box, this.editor.signals);
        const gizmo = new EditBoxGizmo(box, this.editor);

        let pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'strong';
        pointPicker.straightSnaps.delete(AxisSnap.X);
        pointPicker.straightSnaps.delete(AxisSnap.Y);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        pointPicker.straightSnaps.add(new AxisSnap("Square", new THREE.Vector3(1, 1, 0)));
        pointPicker.straightSnaps.add(new AxisSnap("Square", new THREE.Vector3(1, -1, 0)));

        const { point: p1, info: { snap } } = pr1 = await pointPicker.execute({ result: pr1 }).resource(this);
        pointPicker.restrictToPlaneThroughPoint(p1, snap);

        const mode = new RectangleModeKeyboardGizmo(this.editor);
        const m = mode.execute(e => {
            switch (e) {
                case 'mode':
                    const command = new CenterBoxCommand(this.editor);
                    command.pr1 = pr1;
                    command.pr2 = pr2;
                    this.editor.enqueue(command, true);
            }
        }).resource(this);

        const rect = new CornerRectangleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        rect.p1 = p1;
        const { point: p2, info: { orientation } } = pr2 = await pointPicker.execute(result => {
            const { point: p2, info: { orientation } } = pr2 = result;
            rect.p2 = p2;
            rect.orientation = orientation;
            rect.update();
        }, { result: pr2 }).resource(this);
        rect.cancel();
        m.finish();

        box.p1 = p1;
        box.p2 = p2;
        box.orientation = orientation;

        const keyboard = new PossiblyBooleanKeyboardGizmo("box", this.editor);
        keyboard.prepare(box).resource(this);

        pointPicker = new PointPicker(this.editor);
        pointPicker.restrictToLine(p2, box.heightNormal);
        await pointPicker.execute(({ point: p3 }) => {
            box.p3 = p3;
            box.update();
            keyboard.toggle(box.isOverlapping);
        }).resource(this);

        dialog.execute(params => {
            gizmo.render(params);
            box.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        dialog.prompt("Select target bodies", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.selection.selected.add(box.targets);
            return objectPicker.execute(async delta => {
                const targets = [...objectPicker.selection.selected.solids];
                box.targets = targets;
                await box.update();
                keyboard.toggle(box.isOverlapping);
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
        }, async () => {
            box.targets = [];
            await box.update();
            keyboard.toggle(box.isOverlapping);
        });

        gizmo.basis = box.basis;
        gizmo.position.copy(box.p1);
        gizmo.execute(async (params) => {
            dialog.render();
            await box.update();
        }).resource(this);

        await this.finished;

        const results = await box.commit() as visual.Solid[];
        selection.add(results);
    }
}
```
