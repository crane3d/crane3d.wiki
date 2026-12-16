# CenterEllipseCommand

## 1. 命令名称

- **命令类名**：`CenterEllipseCommand`
- **工具栏提示**：Center ellipse
- **源文件路径**：`src/commands/ellipse/EllipseCommand.ts`

## 2. 命令说明

### 功能概述

通过指定椭圆中心、长半轴端点和短半轴端点创建一条椭圆形草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象，绘制在当前构造平面或捕捉平面上。
- **触发方式**：通过左侧工具栏椭圆工具组或命令面板启动。

### 操作步骤

1. 启动命令后，在视口中点击确定椭圆中心点。
2. 移动光标并点击确定第一条半轴（方向与长度）。
3. 移动光标并点击确定第二条半轴的长度，完成椭圆创建。

### 当前支持的参数与选项

- 通过三步点选（中心点 → 第一半轴 → 第二半轴）配合三维捕捉完成创建。
- **说明**：当前版本不包含独立的椭圆参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { CenterEllipseFactory, ThreePointEllipseFactory } from "./EllipseFactory";
import LineFactory from '../line/LineFactory';

export class CenterEllipseCommand extends Command {
    async execute(): Promise<void> {
        const ellipse = new CenterEllipseFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        const { point } = await pointPicker.execute().resource(this);
        ellipse.center = point;

        pointPicker.restrictToPlaneThroughPoint(point);
        pointPicker.straightSnaps.delete(AxisSnap.Z);

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = point;
        const { point: p2 } = await pointPicker.execute(({ point }) => {
            line.p2 = point;
            line.update();
        }).resource(this);
        line.cancel();
        ellipse.p2 = p2;

        await pointPicker.execute(({ point }) => {
            ellipse.p3 = point;
            ellipse.update();
        }).resource(this);

        const result = await ellipse.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
