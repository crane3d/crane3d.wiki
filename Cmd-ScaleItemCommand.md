# ScaleItemCommand

## 1. 命令名称

- **命令类名**：`ScaleItemCommand`
- **源文件路径**：`src/commands/translate/TranslateCommand.ts`

## 2. 命令说明

### 功能概述

使用三维缩放 Gizmo 或精确比例输入，对选中的一个或多个实体或曲线执行等比或分轴缩放。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：选中实体或曲线后按 `S`（通过 `ScaleCommand` 自动调用）。

### 操作步骤

1. 选中实体或曲线，按 `S` 启动缩放命令。
2. 拖动单轴手柄、平面手柄或中心等比缩放柄，或在 `ScaleDialog` 中输入精确 XYZ 比例。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`XYZ`（`scale.x`、`scale.y`、`scale.z`）。
- **命令内快捷键**：
  - `X` / `Y` / `Z`：单轴缩放；`Shift + Z` / `Shift + X` / `Shift + Y`：XY / YZ / XZ 平面缩放；`S`：三轴等比缩放。
  - `F`：自由对齐缩放（`FreestyleItemScaleCommand`）；`V`：重设缩放中心（Pivot）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from '../../kernel/index';
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { GConstructor } from "../../util/Util";
import * as visual from "../../visual_model/VisualModel";
import { DraftSolidFactory } from "../modifyface/DraftSolidFactory";
import { ActionFaceCommand } from "../modifyface/ModifyFaceCommand";
import { MoveControlPointCommand, RotateControlPointCommand, ScaleControlPointCommand } from "../modify_contour/ModifyContourCommand";
import { FreestyleDraftSolidCommand, FreestyleItemScaleCommand, FreestyleMoveItemCommand, FreestyleRotateItemCommand } from "./FreestyleTranslateCommand";
import { MoveDialog } from "./MoveDialog";
import { MoveGizmo } from './MoveGizmo';
import { MoveKeyboardGizmo } from "./MoveKeyboardGizmo";
import { ProjectingBasicScaleFactory } from "./ProjectCurveFactory";
import { RotateDialog } from "./RotateDialog";
import { RotateGizmo } from './RotateGizmo';
import { RotateKeyboardGizmo } from "./RotateKeyboardGizmo";
import { ScaleDialog } from "./ScaleDialog";
import { ScaleGizmo } from "./ScaleGizmo";
import { ScaleKeyboardGizmo } from "./ScaleKeyboardGizmo";
import { MoveEmptyFactory, RotateEmptyFactory, ScaleEmptyFactory } from "./TranslateEmptyFactory";
import { MoveItemFactory, RotateItemFactory } from './TranslateItemFactory';

abstract class AbstractScaleCommand extends Command implements PivotCommand {
    choosePivot = false;

    async execute(): Promise<void> {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves, ...editor.selection.selected.empties];

        const bbox = new THREE.Box3();
        for (const object of objects) bbox.expandByObject(object);
        const centroid = new THREE.Vector3();
        bbox.getCenter(centroid);

        const scale = this.makeFactory();

        const gizmo = new ScaleGizmo(scale, editor);
        const dialog = new ScaleDialog(scale, editor.signals);
        const keyboard = new ScaleKeyboardGizmo(editor);

        dialog.execute(async (params) => {
            await scale.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(s => {
            scale.update();
            dialog.render();
        }).resource(this);

        await choosePivot.call(this, this.choosePivot, centroid, scale, gizmo);
        keyboard.execute(onKeyPress(this.constructor as GConstructor<PivotCommand>, gizmo, FreestyleItemScaleCommand).bind(this)).resource(this);

        await this.finished;

        const selection = await scale.commit();
        this.editor.selection.selected.add(selection);
    }

    protected abstract makeFactory(): ProjectingBasicScaleFactory | ScaleEmptyFactory;
}

export class ScaleItemCommand extends AbstractScaleCommand {
    makeFactory(): ProjectingBasicScaleFactory {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];
        const scale = new ProjectingBasicScaleFactory(editor.db, editor.materials, editor.signals).resource(this);
        scale.items = objects;
        return scale;
    }
}
```
