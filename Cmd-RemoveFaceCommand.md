# RemoveFaceCommand

## 1. 命令名称

- **命令类名**：`RemoveFaceCommand`
- **源文件路径**：`src/commands/delete/DeleteCommand.ts`

## 2. 命令说明

### 功能概述

删除实体上选中的一个或多个面，并尝试延伸相邻面自动补洞以保持实体封闭；若常规删除失败，会自动回退尝试 `PurifyFaceFactory` 清理。当选中普通面按 `X` / `Delete` / `Backspace` 时由 `DeleteCommand` 自动调用。

### 适用对象与入口

- **适用对象**：实体上的一个或多个面（Face）。
- **触发方式**：选中面后按 `X` / `Delete` / `Backspace`，或从命令面板执行（对应 Plasticity 的 Delete Face）。

### 操作步骤

1. 在面选择模式下选中需要删除的面。
2. 执行命令，内核自动移除所选面并尝试延伸周围面封闭缺口。

### 当前支持的说明

- 本命令直接执行提交，无参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { PurifyFaceCommand } from "../modifyface/ModifyFaceCommand";
import { FilletFaceFactory, ModifyEdgeFactory, PurifyFaceFactory, RemoveFaceFactory } from "../modifyface/ModifyFaceFactory";
import { RemoveContourPointFactory } from "../modify_contour/ModifyContourPointFactory";

export class RemoveFaceCommand extends Command {
    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const parent = faces[0].parentItem as visual.Solid;

        try {
            const removeFace = new RemoveFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
            removeFace.solid = parent;
            removeFace.faces = faces;
            await removeFace.commit();
        } catch {
            const removeFace = new PurifyFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
            removeFace.solid = parent;
            removeFace.faces = faces;
            await removeFace.commit();
        }
    }
}
```
