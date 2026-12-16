# RefilletFaceCommand

## 1. 命令名称

- **命令类名**：`RefilletFaceCommand`
- **源文件路径**：`src/commands/modifyface/ModifyFaceCommand.ts`

## 2. 命令说明

### 功能概述

直接修改实体上已有圆角面的圆角半径，无需先删除再重新倒圆。当选中圆角面并执行 `ModifyFaceCommand` 时会自动分发到此命令。

### 适用对象与入口

- **适用对象**：实体上已有的圆角面（Face）。
- **触发方式**：选中圆角面后由 `ModifyFaceCommand` 自动调用，或在命令面板中执行。

### 操作步骤

1. 选中实体上的一个或多个已有圆角面并启动命令。
2. 拖动视口中的半径手柄（`RefilletGizmo`）或按 `D` 直接输入新的圆角半径。
3. 按 `Enter` 或右键确认提交，系统自动更新圆角并重新选中更新后的实体。

### 当前支持的快捷键

- `D`：调节新圆角半径（`gizmo:refillet-face:distance`）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from "../../kernel/index";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { Quasimode } from "../../command/Quasimode";
import { SelectionMode } from "../../selection/SelectionModeSet";
import * as visual from "../../visual_model/VisualModel";
import { MoveGizmo } from "../translate/MoveGizmo";
import { ActionFaceFactory, PurifyFaceFactory } from "./ModifyFaceFactory";
import { FilletFaceFactory } from "./ModifyFaceFactory";
import { OffsetFaceDialog } from "./OffsetFaceDialog";
import { MultiOffsetFactory } from "./OffsetFaceFactory";
import { OffsetFaceGizmo } from "./OffsetFaceGizmo";
import { OffsetFaceKeyboardGizmo } from "./OffsetFaceKeyboardGizmo";
import { RefilletGizmo } from "./RefilletGizmo";

export class RefilletFaceCommand extends Command {
    point?: THREE.Vector3;

    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const parent = faces[0].parentItem as visual.Solid;

        const factory = new FilletFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        factory.solid = parent;
        factory.faces = faces;

        const gizmo = new RefilletGizmo(factory, this.editor, this.point);

        gizmo.execute(async (params) => {
            await factory.update();
        }).resource(this);

        await this.finished;

        const result = await factory.commit() as visual.Solid;
        this.editor.selection.selected.addSolid(result);
    }
}
```
