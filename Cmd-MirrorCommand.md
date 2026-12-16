# MirrorCommand

## 1. 命令名称

- **命令类名**：`MirrorCommand`
- **工具栏提示**：Mirror
- **源文件路径**：`src/commands/mirror/MirrorCommand.ts`

## 2. 命令说明

### 功能概述

沿世界坐标平面（X/Y/Z 及其负方向）或自定义基准平面镜像复制选中的实体或曲线，支持沿镜像面先切割再对称合并（类似对称建模工作流）。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **默认快捷键**：`Alt + X`。

### 操作步骤

1. 选中一个或多个实体或曲线，按 `Alt + X` 启动镜像命令。
2. 通过视口中的镜像 Gizmo 或按 `X` / `Y` / `Z`（及 `Shift + X/Y/Z`）选择镜像平面；按 `V` 可重设镜像平面基准点，按 `F` 切换至自由镜像（`FreestyleMirrorCommand`）。
3. 在对话框中按需勾选 `Cut`（沿镜像面裁切）与 `Union`（将两半布尔合并）。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框选项**：
  - `Cut (Slice down mirror plane)`：沿镜像平面切割原实体。
  - `Union (Merge halves together)`：自动合并原实体与镜像体。
  - `Select curves or solids`：重新选择参与镜像的对象。
- **命令内快捷键**：
  - `X` / `Y` / `Z`：沿正方向平面镜像；`Shift + X` / `Shift + Y` / `Shift + Z`：沿负方向平面镜像。
  - `F`：自由镜像模式；`V`：重设基准点（Pivot）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command, { EditorLike } from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import { ModifiesSelection } from "../../selection/SelectionDatabase";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { PhantomLineFactory } from '../line/LineFactory';
import { MirrorDialog } from "./MirrorDialog";
import { MirrorFactory, MultiSymmetryFactory, SymmetryFactory } from "./MirrorFactory";
import { MirrorGizmo } from "./MirrorGizmo";
import { MirrorKeyboardGizmo } from "./MirrorKeyboardGizmo";

export class MirrorCommand extends Command {
    async execute(): Promise<void> {
        const mirror = MakeMirrorFactory(this.editor, this.editor.selection.selected).resource(this);

        const gizmo = new MirrorGizmo(mirror, this.editor);
        const dialog = new MirrorDialog(mirror, this.editor.signals);
        const keyboard = new MirrorKeyboardGizmo(this.editor);

        dialog.execute(async (params) => {
            await mirror.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(s => {
            mirror.update();
        }).resource(this);

        keyboard.execute(async (s) => {
            switch (s) {
                case 'free':
                    this.cancel();
                    this.editor.enqueue(new FreestyleMirrorCommand(this.editor), true);
            }
        }).resource(this);

        const objectPicker = new ObjectPicker(this.editor);
        objectPicker.execute(async delta => {
            const selection = objectPicker.selection.selected;
            if (selection.faces.size === 0) return;
            mirror.move = 0;
            mirror.plane = selection.faces.first;
            gizmo.render(mirror);
            mirror.update();
        }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Face).resource(this);

        await this.finished;

        const result = await mirror.commit();
        this.editor.selection.selected.add(result);
    }
}
```
