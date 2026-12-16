# ThreePointEllipseCommand

## 1. 命令名称

- **命令类名**：`ThreePointEllipseCommand`
- **工具栏提示**：Three-point ellipse
- **源文件路径**：`src/commands/ellipse/EllipseCommand.ts`

## 2. 命令说明

### 功能概述

通过依次指定长轴两端点（或中心与轴端点）及第三个边界点，创建一条沿任意方向倾斜的椭圆形草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏椭圆工具组或命令面板启动。

### 操作步骤

1. 启动三点椭圆命令，依次点击确定第一点与第二点（定义椭圆主轴方向与跨度）。
2. 移动光标并点击确定第三点（控制另一轴向的宽度），完成椭圆绘制。

### 当前支持的说明

- 通过三点点选配合三维捕捉完成，无独立参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { CenterEllipseFactory, ThreePointEllipseFactory } from "./EllipseFactory";
import LineFactory from '../line/LineFactory';

export class ThreePointEllipseCommand extends Command {
    async execute(): Promise<void> {
        const ellipse = new ThreePointEllipseFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        const { point } = await pointPicker.execute().resource(this);
        ellipse.p1 = point;

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = point;
        const { point: p2 } = await pointPicker.execute(({ point }) => {
            line.p2 = point;
            line.update();
        }).resource(this);
        line.cancel();
        ellipse.p2 = p2;

        await pointPicker.execute(({ point: p3 }) => {
            ellipse.p3 = p3;
            ellipse.update();
        }).resource(this);

        const result = await ellipse.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
