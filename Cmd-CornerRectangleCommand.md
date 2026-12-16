# CornerRectangleCommand

## 1. 命令名称

- **命令类名**：`CornerRectangleCommand`
- **工具栏提示**：Corner rectangle
- **源文件路径**：`src/commands/rect/RectangleCommand.ts`

## 2. 命令说明

### 功能概述

通过指定两个对角点创建一条闭合矩形草图曲线，闭合后会自动生成可拉伸的 2D 平面区域（Region）。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **默认快捷键**：`Shift + Q`。

### 操作步骤

1. 按 `Shift + Q` 启动角点矩形命令。
2. 在视口中点击确定矩形的第一个角点。
3. 移动光标并点击确定对角点（按 `Alt` 可在角点/中心模式间切换）。
4. 按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **模式切换**：`Alt` 键切换角点/中心绘制模式。
- **编辑阶段参数与快捷键**：支持 `Width`（`D`）、`Length`（`F`）数值调整。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { PointPicker, PointResult } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import LineFactory from '../line/LineFactory';
import { RectangleDialog } from "./RectangleDialog";
import { CenterRectangleFactory, CornerRectangleFactory, EditCenterRectangleFactory, EditCornerRectangleFactory, EditThreePointRectangleFactory, ThreePointRectangleFactory } from './RectangleFactory';
import { EditRectangleGizmo } from "./RectangleGizmo";
import { RectangleModeKeyboardGizmo } from "./RectangleModeKeyboardGizmo";

export class CornerRectangleCommand extends Command {
    pr1?: PointResult;
    pr2?: PointResult;

    async execute(): Promise<void> {
        const rect = new CornerRectangleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        rect.constructionPlane = this.editor.activeViewport?.constructionPlane;
        let { pr1, pr2 } = this;

        const pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'strong';
        pointPicker.straightSnaps.delete(AxisSnap.X);
        pointPicker.straightSnaps.delete(AxisSnap.Y);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        pointPicker.straightSnaps.add(new AxisSnap("Square", new THREE.Vector3(1, 1, 0)));
        pointPicker.straightSnaps.add(new AxisSnap("Square", new THREE.Vector3(1, -1, 0)));

        const { point: p1, info: { snap } } = pr1 = await pointPicker.execute({ result: pr1 }).resource(this);
        pointPicker.restrictToPlaneThroughPoint(p1, snap);
        rect.p1 = p1;

        const keyboard = new RectangleModeKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'mode':
                    const command = new CenterRectangleCommand(this.editor);
                    command.pr1 = pr1;
                    command.pr2 = pr2;
                    this.editor.enqueue(command, true);
            }
        }).resource(this);

        pr2 = await pointPicker.execute(result => {
            const { point: p2, info: { orientation } } = pr2 = result;
            rect.p2 = p2;
            rect.orientation = orientation;
            rect.update();
        }, { result: pr2 }).resource(this);

        const result = await rect.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);

        const next = new EditCornerRectangleCommand(this.editor);
        next.pr1 = pr1;
        next.pr2 = pr2;
        next.rectangle = result;
        this.editor.enqueue(next, false);
    }
}
```
