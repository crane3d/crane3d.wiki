# RotateCommand

## 1. 命令名称

- **命令类名**：`RotateCommand`
- **工具栏提示**：Rotate
- **源文件路径**：`src/commands/translate/TranslateCommand.ts`

## 2. 命令说明

### 功能概述

统一的旋转分发命令：根据当前选中的对象类型，自动分发到对应的旋转子命令（倾斜拔模面、旋转实体/曲线、旋转控制点或旋转参考图）。

### 适用对象与入口

- **适用对象**：实体（Solid）、曲线（Curve）、面（Face）、控制点（ControlPoint）、参考图/空对象（Empty）。
- **默认快捷键**：`R`。

### 操作步骤

1. 选中待旋转的对象或子元素，按 `R` 启动旋转：
   - 选中**面** → 分发至 `DraftSolidCommand`（拔模斜度）；
   - 选中**实体或曲线** → 分发至 `RotateItemCommand`；
   - 选中**控制点** → 分发至 `RotateControlPointCommand`；
   - 选中**参考图/空对象** → 分发至 `RotateEmptyCommand`。
2. 拖动旋转 Gizmo 或使用轴向快捷键定位，按 `Enter` 或右键确认。

### 当前支持的快捷键

- `X` / `Y` / `Z` 锁定旋转轴，`R` 绕屏幕视向轴旋转，`F` 自由模式，`V` 重设旋转中心（Pivot）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from '../../kernel/index';
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { GConstructor } from "../../util/Util";
import * as visual from "../../visual_model/VisualModel";
import { DraftSolidFactory } from "../modifyface/DraftSolidFactory";
import { ActionFaceCommand } from "../modifyface/ModifyFaceCommand";
import { MoveControlPointCommand, RotateControlPointCommand, ScaleControlPointCommand } from "../modify_contour/ModifyContourCommand";
import { FreestyleDraftSolidCommand, FreestyleItemScaleCommand, FreestyleMoveItemCommand, FreestyleRotateItemCommand } from "./FreestyleTranslateCommand";
import { MoveDialog } from "./MoveDialog";
import { MoveGizmo } from './MoveGizmo';
import { MoveKeyboardGizmo } from "./MoveKeyboardGizmo";
import { ProjectingBasicScaleFactory } from "./ProjectCurveFactory";
import { RotateDialog } from "./RotateDialog";
import { RotateGizmo } from './RotateGizmo';
import { RotateKeyboardGizmo } from "./RotateKeyboardGizmo";
import { ScaleDialog } from "./ScaleDialog";
import { ScaleGizmo } from "./ScaleGizmo";
import { ScaleKeyboardGizmo } from "./ScaleKeyboardGizmo";
import { MoveEmptyFactory, RotateEmptyFactory, ScaleEmptyFactory } from "./TranslateEmptyFactory";
import { MoveItemFactory, RotateItemFactory } from './TranslateItemFactory';

export class RotateCommand extends Command {
    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;
        if (selected.faces.size > 0) {
            const command = new DraftSolidCommand(this.editor);
            this.editor.enqueue(command, true);
        } else if (selected.solids.size > 0 || selected.curves.size > 0) {
            const command = new RotateItemCommand(this.editor);
            this.editor.enqueue(command, true);
        } else if (selected.controlPoints.size > 0) {
            const command = new RotateControlPointCommand(this.editor);
            this.editor.enqueue(command, true);
        } else if (selected.empties.size > 0) {
            const command = new RotateEmptyCommand(this.editor);
            this.editor.enqueue(command, true);
        }
    }
}
```
