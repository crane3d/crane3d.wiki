# CenterBoxCommand

## 1. 命令名称

- **命令类名**：`CenterBoxCommand`
- **工具栏提示**：Center box
- **源文件路径**：`src/commands/box/BoxCommand.ts`

## 2. 命令说明

### 功能概述

通过指定底面中心点、角点及高度，快速创建一个三维长方体实体，并支持在创建过程中直接与现有实体执行布尔运算。

### 适用对象与入口

- **适用对象**：无需预先选择对象；若场景中已有实体且发生相交，可自动触发布尔预览。
- **默认快捷键**：`Shift + V`。

### 操作步骤

1. 按 `Shift + V` 启动中心长方体命令。
2. 在视口中点击确定底面中心点（可捕捉网格、构造平面或已有几何特征）。
3. 移动光标并点击确定底面角点（按住 `Alt` 可在角点矩形与中心矩形模式间切换）。
4. 沿高度方向拖动并点击确定高度，按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **尺寸调节**：`D`（宽度 Width）、`F`（长度 Length）、`H`（高度 Height）。
- **实时布尔模式**：
  - `Q`：并集（Union）；`W`：差集（Difference）；`E`：交集（Intersect）；`R`：创建新实体（New Body）。
- **矩形模式切换**：`Alt` 键切换中心/角点底面绘制模式。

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

export class CenterBoxCommand extends Command {
    pr1?: PointResult;
    pr2?: PointResult;

    async execute(): Promise<void> {
        const box = new PossiblyBooleanCenterBoxFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selection = this.editor.selection.selected;
        box.targets = [...selection.solids];
        let { pr1, pr2 } = this;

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
                    const command = new CornerBoxCommand(this.editor);
                    command.pr1 = pr1;
                    command.pr2 = pr2;
                    this.editor.enqueue(command, true);
            }
        }).resource(this);

        const rect = new CenterRectangleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        rect.p1 = p1;
        const { point: p2, info: { orientation } } = pr2 = await pointPicker.execute(({ point: p2, info: { orientation } }) => {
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

        const results = await box.commit() as visual.Solid[];
        selection.add(results);
    }
}
```
