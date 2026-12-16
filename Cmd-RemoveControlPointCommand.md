# RemoveControlPointCommand

## 1. 命令名称

- **命令类名**：`RemoveControlPointCommand`
- **源文件路径**：`src/commands/delete/DeleteCommand.ts`

## 2. 命令说明

### 功能概述

从选中的曲线上移除一个或多个指定的控制点，并由内核重新拟合更新曲线形状。当选中控制点后按 `X` / `Delete` / `Backspace` 时由 `DeleteCommand` 自动调用。

### 适用对象与入口

- **适用对象**：曲线上的一个或多个控制点（ControlPoint）。
- **触发方式**：选中控制点后按 `X` / `Delete` / `Backspace`，或从命令面板执行。

### 操作步骤

1. 在控制点选择模式下选中曲线上需要删除的控制点。
2. 执行删除，控制点立即移除并生成更新后的曲线。

### 当前支持的说明

- 本命令直接执行提交，无参数对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { PurifyFaceCommand } from "../modifyface/ModifyFaceCommand";
import { FilletFaceFactory, ModifyEdgeFactory, PurifyFaceFactory, RemoveFaceFactory } from "../modifyface/ModifyFaceFactory";
import { RemoveContourPointFactory } from "../modify_contour/ModifyContourPointFactory";

export class RemoveControlPointCommand extends Command {
    async execute(): Promise<void> {
        const points = [...this.editor.selection.selected.controlPoints];
        const curve = points[0].parentItem;

        const removePoint = new RemoveContourPointFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        removePoint.controlPoints = points;
        removePoint.originalItem = curve;
        removePoint.contour = await removePoint.prepare(curve);

        const newInstances = await removePoint.commit() as visual.SpaceInstance<visual.Curve3D>[];
        for (const inst of newInstances)
            this.editor.selection.selected.addCurve(inst);
    }
}
```
