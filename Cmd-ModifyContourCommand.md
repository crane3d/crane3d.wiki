# ModifyContourCommand

## 1. 命令名称

- **命令类名**：`ModifyContourCommand`
- **工具栏提示**：ModifyCurve
- **源文件路径**：`src/commands/modify_contour/ModifyContourCommand.ts`

## 2. 命令说明

### 功能概述

对平面轮廓曲线的拐角顶点执行交互式圆角（曲线倒圆），通过拖动 Gizmo 实时调整轮廓所有或指定拐角的圆角半径。

### 适用对象与入口

- **适用对象**：包含尖角顶点的曲线/轮廓（Curve）。
- **触发方式**：选中曲线后从命令面板或上下文建议菜单启动（对应 Plasticity 中的 Fillet Curve / Fillet Vertex 能力）。

### 操作步骤

1. 选中一条折线或带尖角的闭合轮廓曲线。
2. 启动命令后，轮廓拐角处显示交互式圆角手柄（`ModifyContourGizmo`）。
3. 拖动单个拐角手柄，或按 `D` 统一调节全部拐角的圆角半径。
4. 按 `Enter` 或右键确认提交，原有曲线将被替换为带圆角的新曲线。

### 当前支持的快捷键

- `D`：统一调节所有拐角的圆角半径（`gizmo:modify-contour:fillet-all`）。
- **说明**：当前版本支持轮廓拐角统一/单点圆角，不包含 G2 曲率连续曲线圆角选项。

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

export class ModifyContourCommand extends Command {
    async execute(): Promise<void> {
        const selected = this.editor.selection.selected;
        let curve = selected.curves.last!;

        const factory = new ModifyContourFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        factory.originalItem = curve;
        factory.contour = await factory.prepare(curve);

        const gizmo = new ModifyContourGizmo(factory, this.editor);
        gizmo.execute(params => {
            factory.update();
        }).resource(this);

        await this.finished;

        const result = await factory.commit() as visual.SpaceInstance<visual.Curve3D>;
        selected.addCurve(result);
    }
}
```
