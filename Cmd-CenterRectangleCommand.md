# CenterRectangleCommand

## 1. 命令名称

- **命令类名**：`CenterRectangleCommand`
- **工具栏提示**：Center rectangle
- **源文件路径**：`src/commands/rect/RectangleCommand.ts`

## 2. 命令说明

### 功能概述

通过指定中心点和任意一个角点，创建一条闭合矩形草图曲线（自动生成可用于拉伸的平面面域）。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏矩形工具组或命令面板启动。

### 操作步骤

1. 启动命令后，在视口中点击确定矩形中心点。
2. 移动光标并点击确定矩形角点（按 `Alt` 可切换为中心/角点绘制模式）。
3. 完成后若进入编辑阶段，可微调宽度与长度并按 `Enter` 确认。

### 当前支持的参数与快捷键

- **模式切换**：`Alt` 键切换矩形绘制模式。
- **编辑阶段参数与快捷键**：对话框支持 `Width`（宽度）与 `Length`（长度）；快捷键 `D` 调宽、`F` 调长。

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

export class CenterRectangleCommand extends Command {
    pr1?: PointResult;
    pr2?: PointResult;

    async execute(): Promise<void> {
        const rect = new CenterRectangleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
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
        rect.p1 = p1;
        pointPicker.restrictToPlaneThroughPoint(p1, snap);

        const keyboard = new RectangleModeKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'mode':
                    const command = new CornerRectangleCommand(this.editor);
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

        const next = new EditCenterRectangleCommand(this.editor);
        next.pr1 = pr1;
        next.pr2 = pr2;
        next.rectangle = result;
        this.editor.enqueue(next, false);
    }
}
```
