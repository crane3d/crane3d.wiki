# CenterPointArcCommand

## 1. 命令名称

- **命令类名**：`CenterPointArcCommand`
- **工具栏提示**：Center-point arc
- **源文件路径**：`src/commands/circle/CircleCommand.ts`

## 2. 命令说明

### 功能概述

通过依次指定圆心、圆弧起点和圆弧终点，创建一段圆弧草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏圆弧工具组或命令面板启动。

### 操作步骤

1. 启动命令后，点击确定圆弧的圆心。
2. 移动光标并点击确定圆弧的起点（同时确定圆弧半径）。
3. 绕圆心移动光标至目标角度，点击确定圆弧终点完成创建。

### 当前支持的参数与选项

- 通过三步点选（圆心 → 起点 → 终点）配合捕捉系统完成创建。
- **说明**：当前版本不包含独立的圆弧角度/半径对话框。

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

export class CenterPointArcCommand extends Command {
    async execute(): Promise<void> {
        const arc = new CenterPointArcFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1, info: { snap } } = await pointPicker.execute().resource(this);
        arc.center = p1;

        pointPicker.restrictToPlaneThroughPoint(p1, snap);

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = p1;
        const { point: p2 } = await pointPicker.execute(({ point }) => {
            line.p2 = point;
            line.update();
        }).resource(this);
        line.cancel();
        arc.p2 = p2;

        await pointPicker.execute(({ point: p3, info: { orientation } }) => {
            arc.p3 = p3;
            arc.orientation = orientation;
            arc.update();
        }).resource(this);

        const result = await arc.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
