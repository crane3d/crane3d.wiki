# CenterCircleCommand

## 1. 命令名称

- **命令类名**：`CenterCircleCommand`
- **工具栏提示**：Center and radius circle
- **源文件路径**：`src/commands/circle/CircleCommand.ts`

## 2. 命令说明

### 功能概述

通过指定圆心与半径（或圆周上一点）创建一条圆形草图曲线，并支持切换水平/垂直方向模式及后续半径编辑。

### 适用对象与入口

- **适用对象**：无需预先选择对象，绘制在当前构造平面或捕捉平面上。
- **默认快捷键**：`Shift + W`。

### 操作步骤

1. 按 `Shift + W` 启动中心圆命令。
2. 在视口中点击确定圆心。
3. 移动光标确定圆的半径并点击完成绘制（拖动过程中可实时捕捉几何点）。
4. 完成后可继续调整半径或按 `Enter` / 右键确认。

### 当前支持的参数与快捷键

- **命令内快捷键**：`V` 切换圆的模式（`gizmo:circle:mode`）。
- **编辑阶段参数**：进入编辑状态后支持对话框修改 `Radius`（半径），或按 `D` 快捷调节半径。
- **说明**：当前版本不支持 Plasticity 的约束系统（Constraint System）或动态尺寸锁定。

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

export class CenterCircleCommand extends Command {
    async execute(): Promise<void> {
        const circle = new CenterCircleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'strong';
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1, info: { snap } } = await pointPicker.execute().resource(this);
        circle.center = p1;

        const keyboard = new CircleKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'mode':
                    circle.toggleMode();
                    circle.update();
            }
        }).resource(this);

        pointPicker.restrictToPlaneThroughPoint(p1, snap);
        await pointPicker.execute(({ point: p2, info: { orientation, viewport } }) => {
            circle.point = p2;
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
