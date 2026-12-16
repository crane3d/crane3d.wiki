# RemoveEdgeCommand

## 1. 命令名称

- **命令类名**：`RemoveEdgeCommand`
- **源文件路径**：`src/commands/delete/DeleteCommand.ts`

## 2. 命令说明

### 功能概述

移除实体上选中的一条或多条边，并尝试合并/重构相邻面拓扑。

### 适用对象与入口

- **适用对象**：实体上的边（Edge）。
- **触发方式**：选中边后从命令面板执行（注意：按 `Delete` / `X` 时 `DeleteCommand` 对边默认不执行删除）。

### 操作步骤

1. 在边选择模式下选中实体上的一条或多条可移除边。
2. 执行命令，由 `ModifyEdgeFactory` 尝试移除所选边并提交结果。

### 当前支持的说明

- 本命令直接执行提交，无参数对话框；若移除该边会导致实体拓扑不合法，内核会拒绝操作。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { PurifyFaceCommand } from "../modifyface/ModifyFaceCommand";
import { FilletFaceFactory, ModifyEdgeFactory, PurifyFaceFactory, RemoveFaceFactory } from "../modifyface/ModifyFaceFactory";
import { RemoveContourPointFactory } from "../modify_contour/ModifyContourPointFactory";

export class RemoveEdgeCommand extends Command {
    async execute(): Promise<void> {
        const edges = [...this.editor.selection.selected.edges];
        const parent = edges[0].parentItem as visual.Solid;

        const removeFace = new ModifyEdgeFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        removeFace.solid = parent;
        removeFace.edges = edges;

        await removeFace.commit();
    }
}
```
