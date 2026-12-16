# MoveItemCommand

## 1. 命令名称

- **命令类名**：`MoveItemCommand`
- **源文件路径**：`src/commands/translate/TranslateCommand.ts`

## 2. 命令说明

### 功能概述

使用三维平移 Gizmo 或精确坐标输入，平移场景中选中的一个或多个实体或曲线。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：选中实体或曲线后按 `G`（通过 `MoveCommand` 自动调用）。

### 操作步骤

1. 选中一个或多个实体或曲线，按 `G` 启动移动命令。
2. 拖动平移 Gizmo 手柄、使用轴向约束快捷键，或在 `MoveDialog` 中输入精确 XYZ 位移。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`XYZ`（`move.x`、`move.y`、`move.z`）。
- **命令内快捷键**：
  - `X` / `Y` / `Z`：锁定单轴；`Shift + Z` / `Shift + X` / `Shift + Y`：锁定 XY / YZ / XZ 平面；`G`：沿屏幕平面移动。
  - `F`：切换至自由两点对齐移动（`FreestyleMoveItemCommand`）；`V`：重新设定基准点（Pivot）。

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

abstract class AbstractMoveCommand extends Command implements PivotCommand {
    choosePivot = false;

    async execute(): Promise<void> {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves, ...editor.selection.selected.empties];

        const bbox = new THREE.Box3();
        for (const object of objects) bbox.expandByObject(object);
        const centroid = bbox.getCenter(new THREE.Vector3());

        const move = this.makeFactory();

        const dialog = new MoveDialog(move, editor.signals);
        const gizmo = new MoveGizmo(move, editor);
        const keyboard = new MoveKeyboardGizmo(editor);

        dialog.execute(async (params) => {
            await move.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(s => {
            move.update();
            dialog.render();
        }).resource(this);

        await choosePivot.call(this, this.choosePivot, centroid, move, gizmo);
        keyboard.execute(onKeyPress(this.constructor as GConstructor<PivotCommand>, gizmo, FreestyleMoveItemCommand).bind(this)).resource(this);

        await this.finished;

        const selection = await move.commit();
        this.editor.selection.selected.add(selection);
    }

    protected abstract makeFactory(): MoveItemFactory | MoveEmptyFactory;
}

export class MoveItemCommand extends AbstractMoveCommand {
    protected makeFactory(): MoveItemFactory {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];
        const move = new MoveItemFactory(editor.db, editor.materials, editor.signals).resource(this);
        move.items = objects;
        return move;
    }

}
```
