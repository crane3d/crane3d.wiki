# ThreePointBoxCommand

## 1. 命令名称

- **命令类名**：`ThreePointBoxCommand`
- **工具栏提示**：Three point Box
- **源文件路径**：`src/commands/box/BoxCommand.ts`

## 2. 命令说明

### 功能概述

通过依次指定底面第一条边的两个端点、底面宽度点以及高度，创建沿任意角度摆放的三维长方体实体，并支持实时布尔运算。

### 适用对象与入口

- **适用对象**：无需预先选择对象；与已有实体相交时支持布尔预览。
- **触发方式**：通过左侧工具栏长方体工具组或命令面板启动。

### 操作步骤

1. 启动三点长方体命令，依次点击确定底面第一条边的起点和终点（定义朝向与长度）。
2. 移动光标点击确定底面宽度。
3. 沿垂直于底面的方向拖动并点击确定高度，按 `Enter` 或右键确认。

### 当前支持的快捷键

- **尺寸快捷键**：`D`（宽）、`F`（长）、`H`（高）。
- **实时布尔快捷键**：`Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { PointPicker, PointResult } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { PossiblyBooleanCenterBoxFactory, PossiblyBooleanCornerBoxFactory, PossiblyBooleanThreePointBoxFactory } from './BoxFactory';
import LineFactory from '../line/LineFactory';
import { CenterRectangleFactory, CornerRectangleFactory, ThreePointRectangleFactory } from '../rect/RectangleFactory';
import { EditBoxGizmo } from "./BoxGizmo";
import { BoxDialog } from "./BoxDialog";
import { ObjectPicker } from "../../command/ObjectPicker";
import { RectangleModeKeyboardGizmo } from "../rect/RectangleModeKeyboardGizmo";
import { SelectionMode } from "../../selection/SelectionModeSet";

export class ThreePointBoxCommand extends Command {
    async execute(): Promise<void> {
        const box = new PossiblyBooleanThreePointBoxFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const selection = this.editor.selection.selected;
        if (selection.solids.size > 0) box.targets = [...selection.solids];

        const line = new LineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const pointPicker = new PointPicker(this.editor);
        const { point: p1 } = await pointPicker.execute().resource(this);
        line.p1 = p1;
        const { point: p2 } = await pointPicker.execute(({ point: p2 }) => {
            line.p2 = p2;
            line.update();
        }).resource(this);
        line.cancel();

        const rect = new ThreePointRectangleFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        rect.p1 = p1;
        rect.p2 = p2;
        const { point: p3 } = await pointPicker.execute(({ point: p3 }) => {
            rect.p3 = p3;
            rect.update();
        }).resource(this);
        rect.cancel();

        const keyboard = new PossiblyBooleanKeyboardGizmo("box", this.editor);
        keyboard.prepare(box).resource(this);

        box.p1 = p1;
        box.p2 = p2;
        box.p3 = p3;
        await pointPicker.execute(({ point: p4 }) => {
            box.p4 = p4;
            box.update();
            keyboard.toggle(box.isOverlapping);
        }).resource(this);

        const results = await box.commit() as visual.Solid[];
        selection.add(results);
    }
}
```
