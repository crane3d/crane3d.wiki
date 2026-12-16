# FreestyleMoveControlPointCommand

## 1. 命令名称

- **命令类名**：`FreestyleMoveControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

自由模式控制点移动命令：通过点选参考起点和目标终点，将曲线上选中的一个或多个控制点按精确的相对位移向量移动。

### 适用对象与入口

- **适用对象**：曲线上的一个或多个控制点（ControlPoint）。
- **触发方式**：在 `MoveControlPointCommand` 执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中曲线上的控制点，按 `G` 后再按 `F` 进入自由移动模式。
2. 点击确定移动参考起点，再移动光标点击目标终点（可捕捉其他顶点、曲线或网格）。
3. 确认后控制点按两点向量平移，曲线实时重算并提交。

### 当前支持的说明

- 通过两点点选直接确定位移向量，不弹出数值对话框。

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

export class FreestyleMoveControlPointCommand extends AbstractFreestyleMoveCommand {
    protected async makeFactory(): Promise<MoveFactoryLike> {
        const { editor } = this;
        const selected = editor.selection.selected;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const move = new MoveContourPointFactory(editor.db, editor.materials, editor.signals).resource(this);
        move.controlPoints = points;
        move.originalItem = curve;
        move.contour = await move.prepare(curve);

        return move;
    }
}
```
