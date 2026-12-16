# ModifyFaceCommand

## 1. 命令名称

- **命令类名**：`ModifyFaceCommand`
- **源文件路径**：`src/commands/modifyface/ModifyFaceCommand.ts`

## 2. 命令说明

### 功能概述

智能面修改分发命令：检查当前选中的实体面类型——若为圆角面，则自动调用 `RefilletFaceCommand` 实时修改既有圆角半径；否则自动调用 `OffsetFaceCommand` 执行推拉/偏移面操作。

### 适用对象与入口

- **适用对象**：实体上的一个或多个面（Face）。
- **触发方式**：在视口中直接拖动/修改选中面或通过命令面板调用。

### 操作步骤

1. 选中实体上的一个或多个面。
2. 启动命令后，系统自动判断所选面是否为圆角面：
   - **圆角面** → 调度 `RefilletFaceCommand` 调整圆角半径；
   - **普通面** → 调度 `OffsetFaceCommand` 沿法向偏移/推拉面。
3. 在对应子命令中拖动 Gizmo 或输入数值，按 `Enter` 确认。

### 当前支持的说明

- 本命令为路由分发命令，具体参数与快捷键请分别参见 `OffsetFaceCommand` 与 `RefilletFaceCommand`。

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

export class ModifyFaceCommand extends Command {
    point?: THREE.Vector3;

    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const fillet = new FilletFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const shouldRefillet = fillet.areFilletFaces(faces); // TODO: some fillets are missed by this
        const command = shouldRefillet ? new RefilletFaceCommand(this.editor) : new OffsetFaceCommand(this.editor);
        command.point = this.point;
        this.editor.enqueue(command, true);
    }
}
```
