# ThreePointCircleCommand

## 1. 命令名称

- **命令类名**：`ThreePointCircleCommand`
- **工具栏提示**：Three-point circle
- **源文件路径**：`src/commands/circle/CircleCommand.ts`

## 2. 命令说明

### 功能概述

通过指定圆周上的三个不共线点，精确创建一条经过这三点的圆形草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏圆工具组或命令面板启动。

### 操作步骤

1. 启动三点圆命令，依次点击确定圆周上的第一点与第二点。
2. 移动光标并点击确定第三点，系统自动计算唯一外接圆并完成创建。

### 当前支持的说明

- 通过三点点选配合几何捕捉完成，无独立参数对话框。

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

export class ThreePointCircleCommand extends Command {
    async execute(): Promise<void> {
        const circle = new ThreePointCircleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        const { point: p1 } = await pointPicker.execute().resource(this);
        circle.p1 = p1;

        const { point: p2 } = await pointPicker.execute().resource(this);
        circle.p2 = p2;

        await pointPicker.execute(({ point: p3, info: { viewport } }) => {
            circle.p3 = p3;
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
