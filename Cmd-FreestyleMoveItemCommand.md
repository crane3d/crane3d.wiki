# FreestyleMoveItemCommand

## 1. 命令名称

- **命令类名**：`FreestyleMoveItemCommand`
- **源文件路径**：`src/commands/translate/FreestyleTranslateCommand.ts`

## 2. 命令说明

### 功能概述

自由模式对象移动命令：通过点选参考起点（From）与目标终点（To），将选中的实体或曲线精确对齐平移到目标位置。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：在 `MoveItemCommand`（按 `G`）执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中实体或曲线，按 `G` 后按 `F` 进入自由移动模式。
2. 点击确定参考起点（例如实体上的某个角点或圆心）。
3. 移动光标并点击目标终点（系统显示辅助引导线并实时预览移动结果），或在 `MoveDialog` 中微调 XYZ 偏移。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与选项

- **对话框参数**：`XYZ`（`move.x`、`move.y`、`move.z` 位移分量）。
- 非常适合“点对点”精准装配对齐。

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

export abstract class AbstractFreestyleMoveCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;

        const move = await this.makeFactory();
        await move.showPhantoms();

        const dialog = new MoveDialog(move, editor.signals);

        dialog.execute(async (params) => {
            await move.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        bbox.makeEmpty();
        for (const item of move.items) bbox.expandByObject(item);
        bbox.getCenter(defaultPosition);

        const line = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
        const pointPicker = new PointPicker(editor);
        const { point: p1 } = await pointPicker.execute({ default: { position: defaultPosition, orientation: defaultOrientation } }).resource(this);
        line.p1 = p1;
        const { point: p2 } = await pointPicker.execute(({ point: p2 }) => {
            line.p2 = p2;
            move.move = p2.clone().sub(p1);
            move.update();
            line.update();
            dialog.render();
        }, { default: { position: origin, orientation: defaultOrientation } }).resource(this);
        move.move = p2.clone().sub(p1);
        line.cancel();
        dialog.finish();

        const selection = await move.commit();
        this.editor.selection.selected.add(selection);

        this.editor.enqueue(new MoveItemCommand(this.editor), false);
    }

    protected abstract makeFactory(): Promise<MoveFactoryLike>;
}

export class FreestyleMoveItemCommand extends AbstractFreestyleMoveCommand {
    protected async makeFactory(): Promise<MoveItemFactory> {
        const { editor } = this;
        const objects = [...editor.selection.selected.solids, ...editor.selection.selected.curves];

        const bbox = new THREE.Box3();
        for (const object of objects)
            bbox.expandByObject(object);
        const centroid = new THREE.Vector3();
        bbox.getCenter(centroid);

        const move = new MoveItemFactory(editor.db, editor.materials, editor.signals).resource(this);
        move.pivot = centroid;
        move.items = objects;
        return move;
    }
}
```
