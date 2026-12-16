# ScaleControlPointCommand

## 1. 命令名称

- **命令类名**：`ScaleControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

使用三维缩放 Gizmo 或比例输入框，对曲线上选中的多个控制点执行等比或分轴缩放。

### 适用对象与入口

- **适用对象**：曲线上的控制点（ControlPoint）。
- **触发方式**：选中控制点后按 `S`（通过 `ScaleCommand` 自动调用）。

### 操作步骤

1. 选中曲线上的多个控制点，按 `S` 启动缩放。
2. 拖动缩放手柄或在 `ScaleDialog` 中输入 XYZ 缩放系数。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`XYZ`（`scale.x`、`scale.y`、`scale.z`）。
- **命令内快捷键**：`X` / `Y` / `Z` 单轴，`Shift + Z/X/Y` 平面，`S` 等比缩放，`F` 自由模式，`V` 重设基准点。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { AbstractFreestyleMoveCommand, AbstractFreestyleRotateCommand, AbstractFreestyleScaleCommand } from "../translate/FreestyleTranslateCommand";
import { MoveDialog } from "../translate/MoveDialog";
import { MoveGizmo } from '../translate/MoveGizmo';
import { MoveKeyboardGizmo } from "../translate/MoveKeyboardGizmo";
import { RotateDialog } from "../translate/RotateDialog";
import { RotateGizmo } from '../translate/RotateGizmo';
import { RotateKeyboardGizmo } from "../translate/RotateKeyboardGizmo";
import { ScaleDialog } from "../translate/ScaleDialog";
import { ScaleGizmo } from "../translate/ScaleGizmo";
import { ScaleKeyboardGizmo } from "../translate/ScaleKeyboardGizmo";
import { choosePivot, onKeyPress } from "../translate/TranslateCommand";
import { MoveFactoryLike, RotateFactoryLike } from '../translate/TranslateItemFactory';
import { ModifyContourFactory } from "./ModifyContourFactory";
import { ModifyContourGizmo } from "./ModifyContourGizmo";
import { FreestyleScaleContourPointFactory, MoveContourPointFactory, RotateContourPointFactory, ScaleContourPointFactory } from "./ModifyContourPointFactory";

export class ScaleControlPointCommand extends Command {
    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const centroid = new THREE.Vector3();
        for (const point of points) centroid.add(point.position);
        centroid.divideScalar(points.length);

        const scale = new ScaleContourPointFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        scale.controlPoints = points;
        scale.originalItem = curve;
        scale.contour = await scale.prepare(curve);
        scale.pivot = centroid;

        const gizmo = new ScaleGizmo(scale, this.editor);
        const dialog = new ScaleDialog(scale, this.editor.signals);
        const keyboard = new ScaleKeyboardGizmo(this.editor);

        dialog.execute(async (params) => {
            await scale.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.position.copy(centroid);
        gizmo.execute(params => {
            scale.update();
        }).resource(this);

        keyboard.execute(async (s) => {
            switch (s) {
                case 'free':
                    this.finish();
                    this.editor.enqueue(new FreestyleScaleControlPointCommand(this.editor), false);
            }
        }).resource(this);

        await this.finished;

        const result = await scale.commit() as visual.SpaceInstance<visual.Curve3D>;
        selected.addCurve(result);
    }
}
```
