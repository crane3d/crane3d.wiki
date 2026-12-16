# ThreePointArcCommand

## 1. 命令名称

- **命令类名**：`ThreePointArcCommand`
- **工具栏提示**：Three-point arc
- **源文件路径**：`src/commands/arc/ThreePointArcCommand.ts`

## 2. 命令说明

### 功能概述

通过依次指定起点、终点以及圆弧经过的第三个点（控制拱高/曲率），创建一段圆弧草图曲线。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏圆弧工具组或命令面板启动。

### 操作步骤

1. 启动三点圆弧命令，点击确定圆弧起点。
2. 移动光标并点击确定圆弧终点（系统显示辅助连线）。
3. 移动光标拖动弧线拱高并点击确定圆弧经过的第三点，完成创建。

### 当前支持的说明

- 通过三步点选配合三维捕捉完成，无独立参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import * as visual from "../../visual_model/VisualModel";
import { ThreePointArcFactory } from "./ArcFactory";
import LineFactory from '../line/LineFactory';


export class ThreePointArcCommand extends Command {
    async execute(): Promise<void> {
        const arc = new ThreePointArcFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        const { point } = await pointPicker.execute().resource(this);
        arc.p1 = point;

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = point;
        const { point: p2 } = await pointPicker.execute(({ point }) => {
            line.p2 = point;
            line.update();
        }).resource(this);
        line.cancel();
        arc.p3 = p2;

        await pointPicker.execute(({ point: p3 }) => {
            arc.p2 = p3;
            arc.update();
        }).resource(this);

        const result = await arc.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
