# RadialArrayCommand

## 1. 命令名称

- **命令类名**：`RadialArrayCommand`
- **工具栏提示**：Radial array
- **源文件路径**：`src/commands/array/RadialArrayCommand.ts`

## 2. 命令说明

### 功能概述

绕指定旋转中心与轴向，将选中的实体或曲线按环形（极坐标）阵列复制为多份，支持设置总夹角、份数以及沿轴向的二次重复阵列。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：选中对象后从命令栏或命令面板启动。

### 操作步骤

1. 选中需要环形阵列的对象并启动命令。
2. 在视口中点击确定旋转中心点（Center Point），视口实时预览环形阵列结果。
3. 使用 `Shift + 滚轮` 增减副本数量，或在 `RadialArrayDialog` 中精确设置角度、数量及轴向重复参数。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Select solids or curves` / `Select center point`：重新拾取对象或中心点。
  - `Degrees`：环形分布角度（如 `360°` 为整圆分布）。
  - `Number`（`num1`）：环形副本数量。
  - `Repeat`（`num2`）与 `Repeat distance`（`step1`）：沿第二方向的重复次数与间距。
  - `Is along axis`：是否沿轴向排布；`Add tangent edges`：相切边选项。
- **命令内快捷键**：`Shift + 滚轮上/下` 增加或减少阵列数量。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { RadialArrayFactory } from "./ArrayFactory";
import { ArrayKeyboardGizmo } from "./ArrayKeyboardGizmo";
import { RadialArrayDialog } from "./RadialArrayDialog";

export class RadialArrayCommand extends Command {
    async execute(): Promise<void> {
        const array = new RadialArrayFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        array.num1 = 1;
        array.num2 = 8;
        array.isAlongAxis = true;
        array.step2 = Math.PI / 4;

        const dialog = new RadialArrayDialog(array, this.editor.signals);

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

        const { point: p1, info: { constructionPlane, orientation, isOrthoMode } } = await dialog.prompt("Select center point", () => {
            const pointPicker = new PointPicker(this.editor);
            return pointPicker.execute().resource(this);
        })();

        const keyboard = new ArrayKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'add':
                    array.num2++;
                    break;
                case 'subtract':
                    array.num2--;
                    break;
            }
            dialog.render();
            array.update();
        }).resource(this);

        const step1 = centroid.sub(p1);
        array.step1 = step1.length();
        array.dir1 = step1.normalize();
        array.dir2 = isOrthoMode
            ? constructionPlane.n.clone().normalize()
            : normal.set(0, 0, 1).applyQuaternion(orientation);
        array.center = p1;

        dialog.render();
        await array.update();

        await this.finished;

        const items = await array.commit();
        this.editor.selection.selected.add(items);
    }
}

const normal = new THREE.Vector3(0, 0, 1);
const bbox = new THREE.Box3();
```
