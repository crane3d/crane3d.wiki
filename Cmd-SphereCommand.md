# SphereCommand

## 1. 命令名称

- **命令类名**：`SphereCommand`
- **工具栏提示**：Sphere
- **源文件路径**：`src/commands/sphere/SphereCommand.ts`

## 2. 命令说明

### 功能概述

通过指定球心和半径创建一个三维球体实体，支持在创建过程中直接与场景中的已有实体执行布尔运算。

### 适用对象与入口

- **适用对象**：无需预先选择对象；与已有实体相交时自动触发布尔预览。
- **默认快捷键**：`Shift + Z`。

### 操作步骤

1. 按 `Shift + Z` 启动球体命令。
2. 在视口中点击确定球心位置。
3. 移动光标确定球体半径并点击完成；若与现有实体相交，可按 `Q` / `W` / `E` / `R` 切换布尔模式。
4. 按 `Enter` 或右键确认提交。

### 当前支持的快捷键

- `Q`：并集（Union）；`W`：差集（Difference）；`E`：交集（Intersect）；`R`：新建实体（New Body）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { PossiblyBooleanSphereFactory } from './SphereFactory';

export class SphereCommand extends Command {
    async execute(): Promise<void> {
        const sphere = new PossiblyBooleanSphereFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selection = this.editor.selection.selected;
        sphere.targets = [...selection.solids];

        const pointPicker = new PointPicker(this.editor);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1 } = await pointPicker.execute().resource(this);
        sphere.center = p1;
        pointPicker.restrictToPlaneThroughPoint(p1);

        const keyboard = new PossiblyBooleanKeyboardGizmo("sphere", this.editor);
        keyboard.prepare(sphere).resource(this);

        await pointPicker.execute(({ point: p2 }) => {
            const radius = p1.distanceTo(p2);
            sphere.radius = radius;
            sphere.update();
            keyboard.toggle(sphere.isOverlapping);
        }).resource(this);

        const results = await sphere.commit() as visual.Solid[];
        selection.add(results);
    }
}
```
