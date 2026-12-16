# RebuildCommand

## 1. 命令名称

- **命令类名**：`RebuildCommand`
- **源文件路径**：`src/commands/CommandLike.ts`

## 2. 命令说明

### 功能概述

重建选中的曲线（重新参数化并调整控制点数量），以简化过于密集的控制点或提升曲线平滑度与均匀性。

### 适用对象与入口

- **适用对象**：一条曲线（Curve）。
- **默认快捷键**：`Alt + Q`。

### 操作步骤

1. 选中需要重建的曲线，按 `Alt + Q` 启动重建命令。
2. 使用 `Shift + 滚轮向上/向下` 实时增加或减少重建后的控制点/阶数密度，观察视口预览。
3. 按 `Enter` 或右键确认提交。

### 当前支持的快捷键与说明

- **命令内快捷键**：
  - `Shift + 滚轮上`：增加重建密度/步进（`gizmo:rebuild:forward`）。
  - `Shift + 滚轮下`：减少重建密度/步进（`gizmo:rebuild:backward`）。
- **与 Plasticity 的差异**：当前版本不包含 Plasticity 的曲面重建（Rebuild Face）以及误差公差/阶数对话框。

## 3. 命令源代码

```ts
import * as visual from "../visual_model/VisualModel";
import * as cmd from "../command/Command";
import { ExportDialog } from './export/ExportDialog';
import { ExportFactory } from './export/ExportFactory';
import { RebuildFactory } from "./rebuild/RebuildFactory";
import { RebuildKeyboardGizmo } from './rebuild/RebuildKeyboardGizmo';

export class RebuildCommand extends cmd.CommandLike {
    index?: number;

    async execute(): Promise<void> {
        const rebuild = new RebuildFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        const item = this.editor.selection.selected.solids.first;

        rebuild.item = item;
        rebuild.index = this.index;
        if (this.index !== undefined) await rebuild.update()

        const keyboard = new RebuildKeyboardGizmo(this.editor);
        await keyboard.execute(e => {
            switch (e) {
                case 'forward':
                    rebuild.index = rebuild.index + 1;
                    break;
                case 'backward':
                    rebuild.index = rebuild.index - 1;
                    break;
            }
            rebuild.update();
        }).resource(this);

        const selection = await rebuild.commit() as visual.Solid;
        this.editor.selection.selected.removeSolid(item);
        this.editor.selection.selected.addSolid(selection);
    }
}
```
