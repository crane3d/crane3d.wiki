# PipeCommand

## 1. 命令名称

- **命令类名**：`PipeCommand`
- **工具栏提示**：Pipe
- **源文件路径**：`src/commands/evolution/PipeCommand.ts`

## 2. 命令说明

### 功能概述

沿选中的路径曲线生成管道或自定义截面扫掠体，内置圆形及正多边形（三角形、六边形等）截面，也支持拾取自定义截面曲线，并可实时与场景实体执行布尔运算。

### 适用对象与入口

- **适用对象**：一条路径曲线（Curve）；可选额外指定一条自定义截面曲线。
- **默认快捷键**：`P`。

### 操作步骤

1. 选中一条路径曲线，按 `P` 启动管道命令。
2. 拖动视口中的截面手柄调节管径，或在 `PipeDialog` 中设置截面边数（`0` 为圆形、`3` 为三角形、`6` 为六边形等）、截面尺寸、壁厚与扭转角。
3. 若与现有实体相交，按 `Q` / `W` / `E` / `R` 切换布尔运算或新建实体；按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Vertex count`：截面顶点数（`0` 表示圆形，`>=3` 表示正多边形）。
  - `Section size`：截面半径/尺寸。
  - `Thickness 1` / `Thickness 2`：空心管道的内外壁厚。
  - `Angle`：截面旋转/扭转角度（`degrees`）。
  - `Select custom profile`：拾取自定义截面曲线。
  - `Select target bodies`：选择参与布尔运算的目标实体。
- **命令内快捷键**：
  - `D`：截面尺寸；`T`：壁厚；`A`：角度。
  - `Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）。

## 3. 命令源代码

```ts
import * as THREE from 'three';
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { SelectionMode } from '../../selection/SelectionModeSet';
import { Y } from '../../util/Constants';
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { PipeDialog } from "./PipeDialog";
import { PossiblyBooleanPipeFactory } from "./PipeFactory";
import { PipeGizmo } from "./PipeGizmo";

export class PipeCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;
        const spine = editor.selection.selected.curves.first;
        const pipe = new PossiblyBooleanPipeFactory(editor.db, editor.materials, editor.signals).resource(this);
        pipe.spine = spine;

        const dialog = new PipeDialog(pipe, editor.signals);
        const keyboard = new PossiblyBooleanKeyboardGizmo("pipe", this.editor);
        const gizmo = new PipeGizmo(pipe, this.editor);

        keyboard.prepare(pipe).resource(this);

        dialog.execute(async (params) => {
            await pipe.update();
            gizmo.render(params);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        dialog.prompt("Select target bodies", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.selection.selected.add(pipe.targets);
            return objectPicker.execute(async delta => {
                const targets = [...objectPicker.selection.selected.solids];
                pipe.targets = targets;
                await pipe.update();
                keyboard.toggle(pipe.isOverlapping);
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
        }, async () => {
            pipe.targets = [];
            keyboard.toggle(pipe.isOverlapping);
            await pipe.update();
        })();

        gizmo.position.copy(pipe.origin);
        gizmo.quaternion.setFromUnitVectors(Y, pipe.direction);
        gizmo.execute(params => {
            pipe.update();
            dialog.render();
        }).resource(this);

        await pipe.update();

        await this.finished;

        const evolved = await pipe.commit();
        editor.selection.selected.add(evolved);
    }
}
```
