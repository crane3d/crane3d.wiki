# PurifyFaceCommand

## 1. 命令名称

- **命令类名**：`PurifyFaceCommand`
- **源文件路径**：`src/commands/modifyface/ModifyFaceCommand.ts`

## 2. 命令说明

### 功能概述

清除实体上选中的圆角或倒角面，并由几何内核自动延伸相邻原始面以恢复未倒圆前的尖角过渡。当选中圆角/倒角面后按 `Delete` / `X` 时，`DeleteCommand` 会自动调用此命令。

### 适用对象与入口

- **适用对象**：实体上的圆角面或倒角面（Face）。
- **触发方式**：选中圆角/倒角面后按 `X` / `Delete` / `Backspace`（自动调用），或从命令面板直接执行（对应 Plasticity 中的 Remove Fillets From Shell）。

### 操作步骤

1. 在面选择模式下选中需要移除的圆角面或倒角面。
2. 执行命令，内核自动移除所选过渡面并重新求交封闭相邻面。

### 当前支持的说明

- 本命令直接执行提交，无参数对话框；若几何无法自然延展封闭，操作会回退报错。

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

export class PurifyFaceCommand extends Command {
    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const parent = faces[0].parentItem as visual.Solid;

        const removeFace = new PurifyFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        removeFace.solid = parent;
        removeFace.faces = faces;

        await removeFace.commit();
    }
}
```
