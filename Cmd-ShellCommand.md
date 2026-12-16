# ShellCommand

## 1. 命令名称

- **命令类名**：`ShellCommand`
- **工具栏提示**：Shell (thicken) solid or stroke (thicken) curve
- **源文件路径**：`src/commands/thin-solid/ShellCommand.ts`

## 2. 命令说明

### 功能概述

统一的抽壳/加厚分发命令：当选中实体或实体面时自动调用 `ThinSolidCommand` 执行抽壳（Hollow/Thicken），当选中曲线时自动调用 `MultilineCommand` 生成双侧加宽轮廓。

### 适用对象与入口

- **适用对象**：实体（Solid）、实体面（Face）或曲线（Curve）。
- **触发方式**：选中对象后从上下文工具栏或命令面板启动。

### 操作步骤

1. 选中实体、开口面或曲线并启动 `ShellCommand`：
   - 选中**实体或面** → 分发至 `ThinSolidCommand`；
   - 选中**曲线** → 分发至 `MultilineCommand`。
2. 在对应子命令中调整厚度或宽度，按 `Enter` 确认。

### 当前支持的说明

- 本命令为路由分发命令，详细参数请参见 `ThinSolidCommand` 与 `MultilineCommand`。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { MultilineCommand } from "../curve/MultilineCommand";
import { FilletMagnitudeGizmo } from '../fillet/FilletGizmo';
import { OffsetFaceGizmo } from "../modifyface/OffsetFaceGizmo";
import { ThinSolidDialog } from "./ThinSolidDialog";
import { ThinSolidFactory } from "./ThinSolidFactory";

export class ShellCommand extends Command {
    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;
        if (selected.solids.size > 0 || selected.faces.size > 0) {
            const command = new ThinSolidCommand(this.editor);
            this.editor.enqueue(command, true);
        } else if (selected.curves.size > 0) {
            const command = new MultilineCommand(this.editor);
            this.editor.enqueue(command, true);
        }
    }
}
```
