# RotateControlPointCommand

## 1. 命令名称

- **命令类名**：`RotateControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

使用三维旋转 Gizmo 或角度输入框，将曲线上选中的多个控制点绕旋转中心和指定轴旋转。

### 适用对象与入口

- **适用对象**：曲线上的控制点（ControlPoint）。
- **触发方式**：选中控制点后按 `R`（通过 `RotateCommand` 自动调用）。

### 操作步骤

1. 选中曲线上的控制点，按 `R` 启动旋转。
2. 拖动旋转环或在 `RotateDialog` 中输入旋转角度与轴向量。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`Angle`（`degrees`）、`Axis`（`axis.x / y / z`）。
- **命令内快捷键**：`X` / `Y` / `Z` 锁轴，`R` 屏幕视向轴，`F` 切换自由模式，`V` 重设基准点。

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

export class RotateControlPointCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;
        const selected = editor.selection.selected;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const centroid = new THREE.Vector3();
        for (const point of points)
            centroid.add(point.position);
        centroid.divideScalar(points.length);

        const rotate = new RotateContourPointFactory(editor.db, editor.materials, editor.signals).resource(this);
        rotate.controlPoints = points;
        rotate.originalItem = curve;
        rotate.contour = await rotate.prepare(curve);
        rotate.pivot = centroid;

        const gizmo = new RotateGizmo(rotate, editor);
        const dialog = new RotateDialog(rotate, editor.signals);
        const keyboard = new RotateKeyboardGizmo(editor);

        dialog.execute(async (params) => {
            await rotate.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.position.copy(centroid);
        gizmo.execute(params => {
            rotate.update();
        }).resource(this);

        keyboard.execute(async (s) => {
            switch (s) {
                case 'free':
                    this.finish();
                    this.editor.enqueue(new FreestyleRotateControlPointCommand(this.editor), false);
            }
        }).resource(this);

        await this.finished;

        const result = await rotate.commit() as visual.SpaceInstance<visual.Curve3D>;
        selected.addCurve(result);
    }
}
```
