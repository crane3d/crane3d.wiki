# ViewportMoveControlPointCommand

## 1. 命令名称

- **命令类名**：`MoveControlPointCommand`（视口控制点直接拖拽命令，区别于 `ModifyContourCommand.ts` 中的 `MoveControlPointCommand`）
- **源文件路径**：`src/commands/modify_contour/ViewportMoveControlPointCommand.ts`

## 2. 命令说明

### 功能概述

视口直接拖拽控制点命令：在视口中直接按住并拖拽曲线控制点时由视口交互控制器触发，无需先按 `G` 键即可快速微调单个控制点位置。

### 适用对象与入口

- **适用对象**：曲线上的单个控制点（ControlPoint）。
- **触发方式**：在控制点选择模式下，直接在视口中鼠标拖拽控制点自动触发（内部命令类名为 `MoveControlPointCommand`，对应源文件 `src/components/viewport/ViewportPointControl.ts`）。

### 操作步骤

1. 切换至控制点选择模式，使曲线控制点可见。
2. 直接按住目标控制点并在视口中拖动，曲线会实时跟随更新。
3. 松开鼠标即自动提交结果并保持更新后的曲线处于选中状态。

### 当前支持的说明

- 本命令专为快捷鼠标拖拽微调设计，不弹出对话框；如需精确数值或轴向锁定位移，请选中控制点后按 `G` 使用 `MoveControlPointCommand`。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { GizmoLike } from "../../command/AbstractGizmo";
import * as cmd from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import { MoveContourPointFactory } from "./ModifyContourPointFactory";

export class MoveControlPointCommand extends cmd.CommandLike {
    controlPoint!: visual.ControlPoint;
    gizmo!: GizmoLike<THREE.Vector3, void>;

    constructor(editor: cmd.EditorLike) { super(editor) }

    async execute(): Promise<void> {
        const { controlPoint, gizmo } = this;
        const modify = new MoveContourPointFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        modify.controlPoints = [controlPoint];
        const curve = controlPoint.parentItem;
        const contour = await modify.prepare(curve);
        modify.contour = contour;
        modify.originalItem = curve;

        await gizmo.execute(delta => {
            modify.move = delta;
            modify.update();
        }).resource(this);

        const result = await modify.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
