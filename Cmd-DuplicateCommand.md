# DuplicateCommand

## 1. 命令名称

- **命令类名**：`DuplicateCommand`
- **工具栏提示**：Duplicate object
- **源文件路径**：`src/commands/duplicate/DuplicateCommand.ts`

## 2. 命令说明

### 功能概述

复制当前选中的实体、曲线、边、面或参考图对象，并在复制完成后自动将选中切换至新副本并进入移动状态（`MoveCommand`），方便立即摆放副本位置。

### 适用对象与入口

- **适用对象**：实体（Solid）、曲线（Curve）、边（Edge，复制为独立曲线）、面（Face，提取复制为独立面片/实体）、参考图/空对象（Empty）。
- **默认快捷键**：`Shift + D`。

### 操作步骤

1. 选中一个或多个实体、曲线、边、面或参考图。
2. 按 `Shift + D` 执行复制：系统原地生成副本、自动选中新对象并立刻激活移动 Gizmo。
3. 拖动 Gizmo 将副本移至目标位置（或直接按 `Esc` 取消移动以保留原地副本），按 `Enter` 或右键确认。

### 当前支持的说明

- **与 Plasticity 的差异**：当前版本仅生成独立几何副本，不支持关联实例（Instance / `Alt + D`）或“复制到面（Alternative Duplicate）”功能。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { Selectable } from "../../selection/SelectionDatabase";
import * as visual from "../../visual_model/VisualModel";
import { CreateFaceFactory } from "../modifyface/ModifyFaceFactory";
import { MoveCommand } from "../translate/TranslateCommand";

export class DuplicateCommand extends Command {
    async execute(): Promise<void> {
        const { editor: { db, scene, selection: { selected: { solids, curves, edges, faces, empties }, selected } } } = this;

        const promises: Promise<Selectable>[] = [];
        for (const solid of solids) promises.push(db.duplicate(solid));
        for (const curve of curves) promises.push(db.duplicate(curve));
        for (const edge of edges) promises.push(db.duplicate(edge));
        for (const empty of empties) promises.push(Promise.resolve(scene.duplicate(empty)));

        if (faces.size > 0) {
            const parent = faces.first.parentItem as visual.Solid;
            const createFace = new CreateFaceFactory(this.editor.db, this.editor.materials, this.editor.signals);
            createFace.solid = parent;
            createFace.faces = [...faces];
            const result = createFace.commit() as Promise<visual.Solid>;
            promises.push(result);
        }

        const objects = await Promise.all(promises);

        for (const solid of solids) selected.removeSolid(solid);
        for (const curve of curves) selected.removeCurve(curve);
        for (const edge of edges) selected.removeEdge(edge);
        for (const face of faces) selected.removeFace(face);
        for (const empty of empties) selected.removeEmpty(empty);

        this.editor.selection.selected.add(objects);

        this.editor.enqueue(new MoveCommand(this.editor), false);
    }
}
```
