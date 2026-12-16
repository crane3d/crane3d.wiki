# FreestyleRotateItemCommand

## 1. 命令名称

- **命令类名**：`FreestyleRotateItemCommand`
- **源文件路径**：`src/commands/translate/FreestyleTranslateCommand.ts`

## 2. 命令说明

### 功能概述

自由模式对象旋转命令：通过点选旋转中心、起始参考点与目标对齐点，将实体或曲线绕自定义轴精准旋转对齐。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：在 `RotateItemCommand`（按 `R`）执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中实体或曲线，按 `R` 后按 `F` 进入自由旋转模式。
2. 点击确定旋转中心（Pivot），再点击确定起始参考方向点。
3. 移动光标至目标方向点并点击，或通过 `RotateGizmo` / `RotateDialog` 精确输入旋转角度。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与选项

- **对话框参数**：`Angle`（角度 `degrees`）、`Axis`（旋转轴 `axis.x / y / z`）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from '../../kernel/index';
import Command from "../../command/Command";
import { AxisHelper } from "../../command/MiniGizmos";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import { PlaneSnap } from "../../editor/snaps/PlaneSnap";
import { PointSnap } from "../../editor/snaps/PointSnap";
import { Y, Z } from "../../util/Constants";
import * as visual from "../../visual_model/VisualModel";
import { PhantomLineFactory } from '../line/LineFactory';
import { DraftSolidFactory } from "../modifyface/DraftSolidFactory";
import { MoveDialog } from "./MoveDialog";
import { ProjectingFreestyleScaleFactory } from "./ProjectCurveFactory";
import { RotateDialog } from "./RotateDialog";
import { RotateGizmo } from './RotateGizmo';
import { ScaleDialog } from "./ScaleDialog";
import { MoveItemCommand, RotateCommand, ScaleCommand } from "./TranslateCommand";
import { FreestyleScaleFactoryLike, MoveItemFactory, MoveFactoryLike, RotateItemFactory, RotateFactoryLike } from './TranslateItemFactory';

export abstract class AbstractFreestyleRotateCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;

        const rotate = await this.makeFactory();
        await rotate.showPhantoms();

        const gizmo = new RotateGizmo(rotate, editor);
        const dialog = new RotateDialog(rotate, editor.signals);

        dialog.execute(async (params) => {
            await rotate.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const axisLine = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
        let pointPicker = new PointPicker(editor);
        const { point: p1 } = await pointPicker.execute().resource(this);
        axisLine.p1 = p1;
        rotate.pivot = p1;
        pointPicker.straightSnaps.delete(AxisSnap.Z);

        const { point: p2 } = await pointPicker.execute(({ point: p2 }) => {
            axisLine.p2 = p2;
            axisLine.update();
        }).resource(this);
        rotate.axis = p2.clone().sub(p1).normalize();

        const axisHelper = new AxisHelper(this.editor.gizmos.default.line, true).resource(this);
        axisHelper.position.copy(p1);
        axisHelper.quaternion.setFromUnitVectors(Y, rotate.axis);
        this.editor.helpers.add(axisHelper);

        const referenceLine = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
        referenceLine.p1 = p1;
        const { point: p3 } = await pointPicker.execute(({ point: p3 }) => {
            referenceLine.p2 = p3;
            referenceLine.update();
        }).resource(this);
        referenceLine.cancel();
        const reference = p3.clone().sub(p1).normalize();

        const angleLine = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
        angleLine.p1 = p1;

        pointPicker = new PointPicker(this.editor);
        pointPicker.restrictToPlane(new PlaneSnap(rotate.axis, p1));
        pointPicker.addSnap(new AxisSnap("180", reference, p1));
        pointPicker.addSnap(new AxisSnap("90", reference.clone().cross(rotate.axis).normalize(), p1));

        const transformation = new THREE.Vector3();
        const quat = new THREE.Quaternion().setFromUnitVectors(rotate.axis, Z);
        const referenceOnZ = reference.applyQuaternion(quat).normalize();
        await pointPicker.execute(({ point: p3 }) => {
            angleLine.p2 = p3;
            angleLine.update();
            transformation.copy(p3).sub(p1).applyQuaternion(quat);

            const angle = Math.atan2(transformation.y, transformation.x) - Math.atan2(referenceOnZ.y, referenceOnZ.x);
            rotate.angle = angle;
            rotate.update();
            dialog.render();
            gizmo.render(rotate);
        }).resource(this);

        angleLine.cancel();
        axisLine.cancel();
        dialog.finish();

        const selection = await rotate.commit();
        this.editor.selection.selected.add(selection);

        this.editor.enqueue(new RotateCommand(this.editor), false);
    }

    protected abstract makeFactory(): Promise<RotateFactoryLike>;
}

export class FreestyleRotateItemCommand extends AbstractFreestyleRotateCommand {
    protected async makeFactory(): Promise<RotateItemFactory> {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];

        const rotate = new RotateItemFactory(editor.db, editor.materials, editor.signals).resource(this);
        rotate.items = objects;
        return rotate;
    }
}
```
