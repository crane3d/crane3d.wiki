# RectangularArrayCommand

## 1. 命令名称

- **命令类名**：`RectangularArrayCommand`
- **工具栏提示**：Rectangular array
- **源文件路径**：`src/commands/array/RectangularArrayCommand.ts`

## 2. 命令说明

### 功能概述

沿一个或两个自定义方向，将选中的实体或曲线按矩形网格规律阵列复制为多份。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：选中对象后从命令面板或上下文建议菜单启动。

### 操作步骤

1. 选中需要阵列的对象并启动命令。
2. 在视口中点击确定第一方向终点（定义方向 1 与间距），视口实时预览阵列结果。
3. 在 `RectangularArrayDialog` 中调整第一方向距离与数量，如需二维网格阵列可继续拾取第二方向终点并设置 `Distance 2` 与 `Repeat`。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Select solids or curves`：重新选择阵列对象。
  - `Select endpoint 1` / `Select endpoint 2`：拾取第一、第二方向终点。
  - `Distance 1` / `Number`（`num1`）：第一方向总距/间距与数量。
  - `Distance 2` / `Repeat`（`num2`）：第二方向距离与重复次数。
- **命令内快捷键**：`Shift + 滚轮上/下` 快速增减阵列数量。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { RectangularArrayFactory } from "./ArrayFactory";
import { ArrayKeyboardGizmo } from "./ArrayKeyboardGizmo";
import { RectangularArrayDialog } from "./RectangularArrayDialog";

export class RectangularArrayCommand extends Command {
    async execute(): Promise<void> {
        const array = new RectangularArrayFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        array.num1 = 8;
        array.num2 = 1;
        array.isAlongAxis = true;

        const dialog = new RectangularArrayDialog(array, this.editor.signals);

        dialog.execute(async params => {
            array.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const selected = await dialog.prompt("Select solids or curves", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.copy(this.editor.selection);
            const min = 1 - objectPicker.selection.selected.curves.size - objectPicker.selection.selected.solids.size;
            return objectPicker.execute(() => { }, min, Number.MAX_SAFE_INTEGER).resource(this)
        })();
        if (selected.solids.size > 0) array.solid = selected.solids.first;
        else if (selected.curves.size > 0) array.curve = selected.curves.first;

        bbox.setFromObject(array.object);
        const centroid = bbox.getCenter(new THREE.Vector3());

        const step1 = new THREE.Vector3();
        await dialog.prompt("Select endpoint 1", () => {
            const pointPicker = new PointPicker(this.editor);
            pointPicker.addAxesAt(centroid);
            return pointPicker.execute(async ({ point, info: { constructionPlane } }) => {
                step1.copy(point).sub(centroid);
                array.step1 = step1.length() / (array.num1 - 1);
                array.dir1 = step1.normalize();
                array.dir2 = constructionPlane.n.clone().normalize().cross(step1);
                array.center = point;
                await array.update();
                dialog.render();
            }).resource(this);
        })();

        const step2 = new THREE.Vector3();
        dialog.prompt("Select endpoint 2", () => {
            const pointPicker = new PointPicker(this.editor);
            pointPicker.addAxesAt(centroid);
            return pointPicker.execute(async ({ point, info: { constructionPlane } }) => {
                step2.copy(point).sub(centroid);
                array.step2 = step2.length() / array.num2;
                array.dir2 = step2.normalize();
                await array.update();
                dialog.render();
            }).resource(this);
        });

        const keyboard = new ArrayKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'add':
                    array.num1++;
                    break;
                case 'subtract':
                    array.num1--;
                    break;
            }
            dialog.render();
            array.update();
        }).resource(this);

        await this.finished;

        const items = await array.commit();
        this.editor.selection.selected.add(items);
    }
}

const bbox = new THREE.Box3();
```
