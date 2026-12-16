# RotateItemCommand

## 1. 命令名称

- **命令类名**：`RotateItemCommand`
- **源文件路径**：`src/commands/translate/TranslateCommand.ts`

## 2. 命令说明

### 功能概述

使用三维旋转 Gizmo 或精确角度输入，旋转场景中选中的一个或多个实体或曲线。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：选中实体或曲线后按 `R`（通过 `RotateCommand` 自动调用）。

### 操作步骤

1. 选中一个或多个实体或曲线，按 `R` 启动旋转命令。
2. 拖动旋转 Gizmo 圆环、使用轴向快捷键，或在 `RotateDialog` 中输入精确角度与旋转轴。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`Angle`（角度 `degrees`）、`Axis`（旋转轴 `axis.x / y / z`）。
- **命令内快捷键**：
  - `X` / `Y` / `Z`：锁定世界坐标轴；`R`：绕当前视图方向旋转。
  - `F`：切换自由三点旋转（`FreestyleRotateItemCommand`）；`V`：重新设定旋转中心（Pivot）。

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

abstract class AbstractRotateCommand extends Command implements PivotCommand {
    choosePivot = false;

    async execute(): Promise<void> {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];

        const bbox = new THREE.Box3();
        for (const object of objects) bbox.expandByObject(object);
        const centroid = new THREE.Vector3();
        bbox.getCenter(centroid);

        const rotate = this.makeFactory();

        const gizmo = new RotateGizmo(rotate, editor);
        const dialog = new RotateDialog(rotate, editor.signals);
        const keyboard = new RotateKeyboardGizmo(editor);

        dialog.execute(async (params) => {
            await rotate.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(s => {
            rotate.update();
            dialog.render();
        }).resource(this);

        await choosePivot.call(this, this.choosePivot, centroid, rotate, gizmo);
        keyboard.execute(onKeyPress(this.constructor as GConstructor<AbstractRotateCommand>, gizmo, FreestyleRotateItemCommand).bind(this)).resource(this);

        await this.finished;

        const selection = await rotate.commit();
        this.editor.selection.selected.add(selection);
    }
    protected abstract makeFactory(): RotateItemFactory | RotateEmptyFactory;
}

export class RotateItemCommand extends AbstractRotateCommand {
    makeFactory(): RotateItemFactory {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];
        const scale = new RotateItemFactory(editor.db, editor.materials, editor.signals).resource(this);
        scale.items = objects;
        return scale;
    }
}
```
