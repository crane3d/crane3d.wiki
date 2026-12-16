# TwoPointCircleCommand

## 1. 命令名称

- **命令类名**：`TwoPointCircleCommand`
- **工具栏提示**：Two-point circle
- **源文件路径**：`src/commands/circle/CircleCommand.ts`

## 2. 命令说明

### 功能概述

通过指定直径的两个端点，快速创建一条圆形草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏圆工具组或命令面板启动。

### 操作步骤

1. 启动两点圆命令，在视口中点击确定圆直径的一个端点。
2. 移动光标并点击确定直径的另一个端点，完成圆形绘制。

### 当前支持的快捷键

- 支持使用 `CircleKeyboardGizmo` 切换模式；进入编辑后可调整半径。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { CenterPointArcFactory } from "../arc/ArcFactory";
import LineFactory from '../line/LineFactory';
import { CircleDialog } from "./CircleDialog";
import { CenterCircleFactory, EditCircleFactory, ThreePointCircleFactory, TwoPointCircleFactory } from './CircleFactory';
import { CircleGizmo } from "./CircleGizmo";
import { CircleKeyboardGizmo } from "./CircleKeyboardGizmo";
import * as THREE from "three";

export class TwoPointCircleCommand extends Command {
    async execute(): Promise<void> {
        const circle = new TwoPointCircleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const keyboard = new CircleKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'mode':
                    circle.toggleMode();
                    circle.update();
                    break;
            }
        }).resource(this);

        const pointPicker = new PointPicker(this.editor);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1, info: { snap } } = await pointPicker.execute().resource(this);
        circle.p1 = p1;

        pointPicker.restrictToPlaneThroughPoint(p1, snap);
        await pointPicker.execute(({ point: p2, info: { orientation, viewport } }) => {
            circle.p2 = p2;
            circle.orientation = orientation;
            circle.update();
        }).resource(this);

        const result = await circle.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);

        const next = new EditCircleCommand(this.editor);
        next.circle = result;
        this.editor.enqueue(next, false);
    }
}
```
