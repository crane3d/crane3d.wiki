# FreestyleRotateControlPointCommand

## 1. 命令名称

- **命令类名**：`FreestyleRotateControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

自由模式控制点旋转命令：通过点选旋转中心、起始参考方向与目标方向，将曲线上选中的多个控制点绕自定义轴精确旋转。

### 适用对象与入口

- **适用对象**：曲线上的控制点（ControlPoint）。
- **触发方式**：在 `RotateControlPointCommand` 执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中曲线控制点，按 `R` 后按 `F` 进入自由旋转模式。
2. 依次点击确定旋转中心（Pivot）与起始参考点。
3. 移动光标旋转至目标角度并点击确认，曲线随之更新。

### 当前支持的说明

- 通过三点交互定义旋转基准与角度，配合三维捕捉使用。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { AbstractFreestyleMoveCommand, AbstractFreestyleRotateCommand, AbstractFreestyleScaleCommand } from "../translate/FreestyleTranslateCommand";
import { MoveDialog } from "../translate/MoveDialog";
import { MoveGizmo } from '../translate/MoveGizmo';
import { MoveKeyboardGizmo } from "../translate/MoveKeyboardGizmo";
import { RotateDialog } from "../translate/RotateDialog";
import { RotateGizmo } from '../translate/RotateGizmo';
import { RotateKeyboardGizmo } from "../translate/RotateKeyboardGizmo";
import { ScaleDialog } from "../translate/ScaleDialog";
import { ScaleGizmo } from "../translate/ScaleGizmo";
import { ScaleKeyboardGizmo } from "../translate/ScaleKeyboardGizmo";
import { choosePivot, onKeyPress } from "../translate/TranslateCommand";
import { MoveFactoryLike, RotateFactoryLike } from '../translate/TranslateItemFactory';
import { ModifyContourFactory } from "./ModifyContourFactory";
import { ModifyContourGizmo } from "./ModifyContourGizmo";
import { FreestyleScaleContourPointFactory, MoveContourPointFactory, RotateContourPointFactory, ScaleContourPointFactory } from "./ModifyContourPointFactory";

export class FreestyleRotateControlPointCommand extends AbstractFreestyleRotateCommand {
    protected async makeFactory(): Promise<RotateFactoryLike> {
        const { editor } = this;
        const selected = editor.selection.selected;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const rotate = new RotateContourPointFactory(editor.db, editor.materials, editor.signals).resource(this);
        rotate.controlPoints = points;
        rotate.originalItem = curve;
        rotate.contour = await rotate.prepare(curve);

        return rotate;
    }
}
```
