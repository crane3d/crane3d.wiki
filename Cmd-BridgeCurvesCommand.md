# BridgeCurvesCommand

## 1. 命令名称

- **命令类名**：`BridgeCurvesCommand`
- **工具栏提示**：Bridge two curves
- **源文件路径**：`src/commands/curve/BridgeCurvesCommand.ts`

## 2. 命令说明

### 功能概述

在两条开放曲线的端点之间创建一条平滑过渡的桥接曲线，用于连接断开的草图或构建具有特定连续性（G1/G2/G3）的过渡轮廓。

### 适用对象与入口

- **适用对象**：两条曲线（Curve）。
- **触发方式**：选中两条曲线后从命令面板或上下文工具栏启动（或启动后由拾取器依次点选端点）。

### 操作步骤

1. 选中两条曲线（或启动命令后在曲线上点选桥接位置）。
2. 系统自动生成两条曲线间的桥接曲线并弹出参数对话框。
3. 在对话框中调整连接类型、端点的张力、方向以及连续性级别（Tangent / G2 / G3）。
4. 按 `Enter` 或点击对话框确认完成创建。

### 当前支持的参数与选项

- **位置参数**：`t1`、`t2` 控制桥接点在两条曲线上的参数位置。
- **曲线类型（Type）**：`Spline`（样条）或 `Bridge`（桥接曲线）。
- **方向翻转（Sense 1 / Sense 2）**：分别反转两端点的切线方向。
- **张力（Tension 1 / Tension 2）**：控制桥接曲线在两端点的饱满程度。
- **连续性（Mating 1 / Mating 2）**：支持 `Tangent`（G1 相切）、`G2`（曲率连续）、`G3`（曲率变化率连续）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { ValidationError } from '../../command/GeometryFactory';
import { PointPicker } from "../../command/point-picker/PointPicker";
import { CurvePointSnap, CurveSnap } from "../../editor/snaps/Snaps";
import * as visual from "../../visual_model/VisualModel";
import { BridgeCurvesDialog } from "./BridgeCurvesDialog";
import BridgeCurvesFactory from "./BridgeCurvesFactory";
import CurveFactory from "./CurveFactory";


export class BridgeCurvesCommand extends Command {
    async execute(): Promise<void> {
        const factory = new BridgeCurvesFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selected = this.editor.selection.selected;

        const dialog = new BridgeCurvesDialog(factory, this.editor.signals);
        dialog.execute(params => {
            factory.update();
            dialog.render();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const pointPicker = new PointPicker(this.editor);
        pointPicker.raycasterParams.Line2.threshold = 50;
        const line = new CurveFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.style = 1;
        const { point: p1, info: { snap: snap1 } } = await pointPicker.execute().resource(this);
        if (!(snap1 instanceof CurveSnap || snap1 instanceof CurvePointSnap))
            throw new ValidationError();

        line.push(p1);
        factory.curve1 = snap1.view;
        factory.t1 = snap1.t(p1);

        line.push(p1);
        const { info: { snap: snap2 } } = await pointPicker.execute(({ point: p2, info: { snap: snap2 } }) => {
            line.last = p2;
            if (line.hasEnoughPoints) line.update();

            if (!(snap2 instanceof CurveSnap || snap2 instanceof CurvePointSnap)) return;
            factory.curve2 = snap2.view;
            factory.t2 = snap2.t(p2);
            factory.update();
            dialog.render();
        }).resource(this);
        if (!(snap2 instanceof CurveSnap || snap2 instanceof CurvePointSnap)) throw new ValidationError();
        line.cancel();

        await this.finished;

        const result = await factory.commit() as visual.SpaceInstance<visual.Curve3D>;
        selected.addCurve(result);
    }
}
```
