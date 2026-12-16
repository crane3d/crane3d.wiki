# FreestyleScaleControlPointCommand

## 1. 命令名称

- **命令类名**：`FreestyleScaleControlPointCommand`
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

自由模式控制点缩放命令：通过点选缩放中心、参考起点和目标点，按自定义方向与比例缩放曲线上选中的控制点集合。

### 适用对象与入口

- **适用对象**：曲线上的控制点（ControlPoint）。
- **触发方式**：在 `ScaleControlPointCommand` 执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中曲线上的多个控制点，按 `S` 后按 `F` 进入自由缩放模式。
2. 点击确定缩放中心（Pivot）与参考起点。
3. 移动光标至目标点并点击确认，控制点按比例缩放并更新曲线。

### 当前支持的说明

- 通过三点点选直接计算缩放比例与方向，不弹出数值对话框。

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

export class FreestyleScaleControlPointCommand extends AbstractFreestyleScaleCommand {
    protected async makeFactory() {
        const { editor, editor: { selection: { selected } } } = this;
        const points = [...selected.controlPoints];
        const curve = points[0].parentItem;

        const centroid = new THREE.Vector3();
        for (const point of points)
            centroid.add(point.position);
        centroid.divideScalar(points.length);

        const scale = new FreestyleScaleContourPointFactory(editor.db, editor.materials, editor.signals).resource(this);
        scale.controlPoints = points;
        scale.originalItem = curve;
        scale.contour = await scale.prepare(curve);
        return scale;
    }
}
```
