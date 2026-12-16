# RemoveItemCommand

## 1. 命令名称

- **命令类名**：`RemoveItemCommand`
- **源文件路径**：`src/commands/delete/DeleteCommand.ts`

## 2. 命令说明

### 功能概述

从几何数据库中删除选中的实体（Solid）与曲线（Curve）。当选中实体或曲线按 `X` / `Delete` / `Backspace` 时由 `DeleteCommand` 自动调用。

### 适用对象与入口

- **适用对象**：实体（Solid）、曲线（Curve）。
- **触发方式**：选中对象后按 `X` / `Delete` / `Backspace`，或从命令面板执行。

### 操作步骤

1. 选中一个或多个实体/曲线。
2. 执行命令后立即从场景中移除，可通过撤销（`Ctrl + Z`）恢复。

### 当前支持的说明

- 本命令直接执行提交，无参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { PurifyFaceCommand } from "../modifyface/ModifyFaceCommand";
import { FilletFaceFactory, ModifyEdgeFactory, PurifyFaceFactory, RemoveFaceFactory } from "../modifyface/ModifyFaceFactory";
import { RemoveContourPointFactory } from "../modify_contour/ModifyContourPointFactory";

export class RemoveItemCommand extends Command {
    async execute(): Promise<void> {
        const items = [...this.editor.selection.selected.curves, ...this.editor.selection.selected.solids];
        const ps = items.map(i => this.editor.db.removeItem(i));
        await Promise.all(ps);
    }
}
```
