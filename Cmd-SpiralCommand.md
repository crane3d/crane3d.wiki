# SpiralCommand

## 1. 命令名称

- **命令类名**：`SpiralCommand`
- **工具栏提示**：Spiral
- **源文件路径**：`src/commands/spiral/SpiralCommand.ts`

## 2. 命令说明

### 功能概述

通过指定中心轴线与半径创建三维螺旋曲线（Spiral / Helix），常用于配合 `PipeCommand` 或 `EvolutionCommand` 构建弹簧、螺纹及缠绕结构。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过左侧工具栏螺旋线图标或命令面板启动。

### 操作步骤

1. 启动螺旋线命令，依次点击两点确定螺旋线的中心轴线（起点与高度方向）。
2. 移动光标点击确定螺旋半径，随后弹出 `SpiralDialog` 与调节 Gizmo。
3. 拖动 Gizmo 或使用快捷键/对话框调整螺距（Step）、半径（Radius）与旋转总角度（Angle）。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`Step`（螺距）、`Radius`（半径）、`Angle`（总角度 `degrees`）。
- **命令内快捷键**：`A` 调整角度，`D` 调整长度/螺距，`R` 调整半径。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import LineFactory from '../line/LineFactory';
import { SpiralDialog } from "./SpiralDialog";
import { SpiralFactory } from "./SpiralFactory";
import { SpiralGizmo } from "./SpiralGizmo";


export class SpiralCommand extends Command {
    async execute(): Promise<void> {
        const spiral = new SpiralFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        const { point: p1 } = await pointPicker.execute().resource(this);
        spiral.p1 = p1;

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = p1;
        const { point: p2 } = await pointPicker.execute(({ point }) => {
            line.p2 = point;
            line.update();
        }).resource(this);
        line.cancel();
        spiral.p2 = p2;

        pointPicker.straightSnaps.delete(AxisSnap.Z);
        pointPicker.restrictToPlaneThroughPoint(p2);

        await pointPicker.execute(({ point }) => {
            spiral.radius = point.distanceTo(p2);
            spiral.p3 = point;
            spiral.update();
        }).resource(this);

        const dialog = new SpiralDialog(spiral, this.editor.signals);
        dialog.execute(params => {
            spiral.update();
        }).resource(this);

        const spiralGizmo = new SpiralGizmo(spiral, this.editor);
        spiralGizmo.execute(params => {
            spiral.update();
            dialog.render();
        }).resource(this);

        await this.finished;

        const result = await spiral.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
