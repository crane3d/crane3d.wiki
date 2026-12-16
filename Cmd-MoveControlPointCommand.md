# MoveControlPointCommand

## 1. 命令名称

- **命令类名**：`MoveControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

使用三维平移 Gizmo 或坐标输入框，平移曲线上选中的一个或多个控制点，实时编辑曲线形态。

### 适用对象与入口

- **适用对象**：曲线上的一个或多个控制点（ControlPoint）。
- **触发方式**：选中控制点后按 `G`（通过 `MoveCommand` 自动调用）。

### 操作步骤

1. 在控制点选择模式下选中曲线上的一个或多个控制点，按 `G`。
2. 拖动平移 Gizmo 箭头/平面，或在 `MoveDialog` 中输入精确的 XYZ 位移分量。
3. 按 `Enter` 或右键确认提交，曲线将按新控制点位置重建。

### 当前支持的参数与快捷键

- **对话框参数**：`XYZ`（`move.x`、`move.y`、`move.z`）。
- **命令内快捷键**：`X` / `Y` / `Z` 锁轴，`Shift + Z/X/Y` 锁平面，`G` 屏幕平面移动，`F` 切换至 `FreestyleMoveControlPointCommand`，`V` 重设基准点。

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

export class MoveControlPointCommand extends Command {
    choosePivot = false;

    async execute(): Promise<void> {
        const { editor } = this;
        const selected = editor.selection.selected;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const move = new MoveContourPointFactory(editor.db, editor.materials, editor.signals).resource(this);
        move.controlPoints = points;
        move.originalItem = curve;
        move.contour = await move.prepare(curve);

        const centroid = new THREE.Vector3();
        for (const point of points) centroid.add(point.position);
        centroid.divideScalar(points.length);

        const dialog = new MoveDialog(move, editor.signals);
        const gizmo = new MoveGizmo(move, editor);
        const keyboard = new MoveKeyboardGizmo(editor);

        choosePivot.call(this, this.choosePivot, centroid, move, gizmo);

        dialog.execute(async (params) => {
            await move.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(params => {
            move.update();
            dialog.render();
        }).resource(this);

        keyboard.execute(onKeyPress(MoveControlPointCommand, gizmo, FreestyleMoveControlPointCommand).bind(this)).resource(this);

        await this.finished;

        const result = await move.commit() as visual.SpaceInstance<visual.Curve3D>;
        selected.addCurve(result);
    }
}
```
