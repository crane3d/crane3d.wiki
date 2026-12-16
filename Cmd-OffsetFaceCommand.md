# OffsetFaceCommand

## 1. 命令名称

- **命令类名**：`OffsetFaceCommand`
- **工具栏提示**：Offset face
- **源文件路径**：`src/commands/modifyface/ModifyFaceCommand.ts`

## 2. 命令说明

### 功能概述

沿面法向推拉（偏移）实体上的一个或多个面，由几何内核自动延伸或裁剪相邻面以保持实体封闭，并支持附带拔模角度或切换偏移模式。

### 适用对象与入口

- **适用对象**：实体上的一个或多个面（Face）。
- **触发方式**：选中面后从上下文工具栏/命令面板启动，或通过 `ModifyFaceCommand` 自动调用。

### 操作步骤

1. 选中实体上的一个或多个面并启动命令。
2. 拖动面法向箭头（`OffsetFaceGizmo`）实时推拉面位置，或在 `OffsetFaceDialog` 中输入精确距离与角度。
3. 可按 `Q` 切换偏移模式，按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Distance`：沿法向偏移距离（正值向外，负值向内）。
  - `Degrees`：附带的倾斜/拔模角度。
  - `Select edges`：辅助选择参考边。
- **命令内快捷键**：
  - `D`：偏移距离；`A`：角度；`Q`：切换偏移模式（`gizmo:offset-face:toggle`）。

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

export class OffsetFaceCommand extends Command {
    point?: THREE.Vector3;

    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;

        const offset = new MultiOffsetFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const faces = [...selected.faces];
        offset.faces = faces;

        const gizmo = new OffsetFaceGizmo(offset, this.editor, this.point);
        const dialog = new OffsetFaceDialog(offset, this.agent, this.editor.signals);
        const keyboard = new OffsetFaceKeyboardGizmo(this.editor);

        const objectPicker = new ObjectPicker(this.editor, undefined, 'viewport-selector[quasimode]');
        objectPicker.copy(this.editor.selection);
        const quasimode = new Quasimode("modify-selection", this.editor, offset, objectPicker);

        gizmo.execute(async (params) => {
            await offset.update();
            dialog.render();
        }).resource(this);

        dialog.execute(async (params) => {
            await offset.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        keyboard.execute(s => {
            switch (s) {
                case 'toggle':
                    offset.toggle();
                    offset.update();
            }
        }).resource(this);

        quasimode.execute(delta => {
            offset.faces = [...objectPicker.selection.selected.faces];
        }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Face).resource(this)

        await this.finished;

        const results = await offset.commit() as visual.Solid[];
        selected.add(results);

        for (const face of selected.faces) selected.removeFace(face);
    }
}
```
