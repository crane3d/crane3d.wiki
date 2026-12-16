# PlaceCommand

## 1. 命令名称

- **命令类名**：`PlaceCommand`
- **工具栏提示**：Place solid or curve
- **源文件路径**：`src/commands/place/PlaceCommand.ts`

## 2. 命令说明

### 功能概述

将选中的实体或曲线从一个源参考平面/点精准放置（贴合对齐）到目标模型的任意表面法向位置，支持实时调整法向偏移、翻转朝向、绕法向旋转及缩放。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **默认快捷键**：`Ctrl + D`。

### 操作步骤

1. 选中要摆放的对象，按 `Ctrl + D` 启动放置命令。
2. 先在待放置对象上点击确定源贴合点（及朝向），再将光标移至目标模型表面点击确定放置位置。
3. 使用 `PlaceGizmo` 或快捷键微调偏移、翻转、旋转角度和缩放比例，按 `Enter` 或右键确认。

### 当前支持的快捷键

- `D`：调整沿目标面法向的偏移距离（`gizmo:place:offset`）。
- `F`：翻转对象朝向（`gizmo:place:flip`）。
- `A`：绕目标面法向旋转角度（`gizmo:place:angle`）。
- `S`：调整放置缩放比例（`gizmo:place:scale`）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { CancellablePromise } from "../../util/CancellablePromise";
import PlaceFactory from "./PlaceFactory";
import { PlaceGizmo } from "./PlaceGizmo";
import { PlaceKeyboardGizmo } from "./PlaceKeyboardGizmo";
import * as visual from '../../visual_model/VisualModel';

export class PlaceCommand extends Command {
    async execute(): Promise<void> {
        const { editor, editor: { db, materials, signals, selection: { selected: { solids, curves }, selected } } } = this;
        const place = new PlaceFactory(db, materials, signals).resource(this);
        place.items = [...solids];

        const keyboard = new PlaceKeyboardGizmo(editor);
        const gizmo = new PlaceGizmo(place, editor);
        let g: CancellablePromise<void> | undefined = undefined;
        const startGizmo = () => {
            if (g !== undefined) return;
            gizmo.disable();
            g = gizmo.execute(s => {
                place.update();
            }).resource(this);
        }

        const pointPicker = new PointPicker(this.editor);
        const { point: origin, info: { orientation: originOrientation } } = await pointPicker.execute(({ point, info: { orientation } }) => {
            startGizmo();
            gizmo.position.copy(point);
            gizmo.quaternion.copy(orientation);
        }).resource(this);
        place.origin = origin;
        place.originOrientation = originOrientation;

        keyboard.execute(s => {
            switch(s) {
                case 'flip':
                    place.flip = !place.flip;
                    place.update();
            }
        }).resource(this);

        await pointPicker.execute(({ point, info: { snap } }) => {
            startGizmo();
            const { orientation } = snap.project(point);
            gizmo.position.copy(point);
            gizmo.quaternion.copy(orientation);
            place.destination = point;
            place.destinationOrientation = orientation;
            place.update();
        }).resource(this);
        gizmo.enable();

        await this.finished;

        const result = await place.commit() as visual.Item[];
        selected.remove([...solids]);
        selected.add(result);
    }
}
```
