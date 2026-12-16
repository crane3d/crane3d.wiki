# EvolutionCommand

## 1. 命令名称

- **命令类名**：`EvolutionCommand`
- **工具栏提示**：Sweep
- **源文件路径**：`src/commands/evolution/EvolutionCommand.ts`

## 2. 命令说明

### 功能概述

扫掠（Sweep）命令：将一个封闭平面区域（Region）或实体面（Face）作为截面轮廓，沿着一条选定的引导路径曲线（Spine Curve）扫掠生成实体或薄壁实体。

### 适用对象与入口

- **适用对象**：截面（闭合平面区域 Region 或实体面 Face）+ 路径曲线（Curve）。
- **默认快捷键**：`Shift + P` 或 `Alt + E`。

### 操作步骤

1. 先选中截面轮廓（面域或面），再按 `Shift + P`（或 `Alt + E`）启动命令；若未选齐，可通过拾取器依次选择截面与路径曲线。
2. 系统沿路径生成扫掠体预览并打开参数对话框。
3. 在对话框中设置扫掠姿态模式（Parallel / Preserve / Orthogonal）及可选薄壁厚度。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框选项**：
  - `Select region or face` / `Select curve`：重新拾取截面或引导路径。
  - `Thickness 1` / `Thickness 2`：两侧薄壁厚度（为 0 时生成实心实体）。
  - `Mode`（截面朝向模式）：`Parallel`（保持平行）、`Preserve`（保持初始角度）、`Orthogonal`（始终正交于路径切线）。
- **命令内快捷键**：`A` 调整角度，`T` 调整壁厚。
- **说明**：当前版本不支持 Plasticity 的多引导线（Guide Rails）或缩放曲线驱动扫掠。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { EvolutionDialog } from "./EvolutionDialog";
import { EvolutionFactory } from "./EvolutionFactory";

export class EvolutionCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;
        const evolution = new EvolutionFactory(editor.db, editor.materials, editor.signals).resource(this);

        const dialog = new EvolutionDialog(evolution, editor.signals);
        const objectPicker = new ObjectPicker(this.editor);
        objectPicker.copy(this.editor.selection);

        dialog.execute(async (params) => {
            await evolution.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const getRegionOrFace = dialog.prompt("Select region or face", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.mode.set(SelectionMode.Face, SelectionMode.Region);
            objectPicker.copy(this.editor.selection, SelectionMode.Face, SelectionMode.Region);
            const min = 1 - objectPicker.selection.selected.regions.size - objectPicker.selection.selected.faces.size;
            return objectPicker.execute(() => { }, min, 1).resource(this)
        });
        const selection = await getRegionOrFace();
        if (selection.faces.size > 0) evolution.face = selection.faces.first;
        else if (selection.regions.size > 0) evolution.region = selection.regions.first;

        const getSpine = dialog.prompt("Select curve", () => {
            objectPicker.mode.set(SelectionMode.Curve);
            return objectPicker.shift(SelectionMode.Curve, 1, 1).resource(this);
        });
        const spine = await getSpine();
        evolution.spine = spine.first;
        evolution.update();

        await this.finished;

        const evolved = await evolution.commit();
        editor.selection.selected.add(evolved);
    }
}
```
