# DeleteCommand

## 1. 命令名称

- **命令类名**：`DeleteCommand`
- **工具栏提示**：Delete
- **源文件路径**：`src/commands/delete/DeleteCommand.ts`

## 2. 命令说明

### 功能概述

统一的智能删除分发命令：根据当前选中的对象类型，自动调用对应的删除或清理子命令（移除实体/曲线、删除面或清除圆角/倒角、删除控制点、删除分组或参考图）。

### 适用对象与入口

- **适用对象**：实体（Solid）、曲线（Curve）、面（Face）、控制点（ControlPoint）、分组（Group）、空对象/参考图（Empty）。（选中边 Edge 时不执行删除）
- **默认快捷键**：`X`、`Delete`、`Backspace`。

### 操作步骤

1. 在视口或大纲视图（Outliner）中选中要删除的对象或拓扑子元素。
2. 按 `X`、`Delete` 或 `Backspace` 立即执行：
   - 若选中**圆角/倒角面**：自动调用 `PurifyFaceCommand` 尝试移除倒圆并恢复原始尖角；
   - 若选中**普通面**：自动调用 `RemoveFaceCommand` 删除并修补相邻面；
   - 若选中**实体或曲线**：调用 `RemoveItemCommand` 从场景中删除；
   - 若选中**曲线控制点**：调用 `RemoveControlPointCommand` 移除控制点；
   - 若选中**分组或参考图**：分别调用 `RemoveGroupCommand` / `RemoveEmptyCommand`。

### 当前支持的说明

- 本命令直接提交并记录撤销历史，无需二次确认对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { PurifyFaceCommand } from "../modifyface/ModifyFaceCommand";
import { FilletFaceFactory, ModifyEdgeFactory, PurifyFaceFactory, RemoveFaceFactory } from "../modifyface/ModifyFaceFactory";
import { RemoveContourPointFactory } from "../modify_contour/ModifyContourPointFactory";

export class DeleteCommand extends Command {
    readonly remember = false;
    
    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;
        if (selected.faces.size > 0) {
            const faces = [...selected.faces];
            const fillet = new FilletFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
            if (fillet.areFilletOrChamferFaces(faces)) {
                const command = new PurifyFaceCommand(this.editor);
                await command.execute();
            } else {
                const command = new RemoveFaceCommand(this.editor);
                await command.execute();
            }
        }
        if (selected.edges.size > 0) return;
        if (selected.solids.size > 0 || selected.curves.size > 0) {
            const command = new RemoveItemCommand(this.editor);
            await command.execute();
        }
        if (selected.controlPoints.size > 0) {
            const command = new RemoveControlPointCommand(this.editor);
            await command.execute();
        }
        if (selected.groups.size > 0) {
            const command = new RemoveGroupCommand(this.editor);
            await command.execute();
        }
        if (selected.empties.size > 0) {
            const command = new RemoveEmptyCommand(this.editor);
            await command.execute();
        }
    }
}
```
