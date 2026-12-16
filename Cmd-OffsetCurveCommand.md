# OffsetCurveCommand

## 1. 命令名称

- **命令类名**：`OffsetCurveCommand`
- **工具栏提示**：Offset Loop
- **源文件路径**：`src/commands/curve/OffsetCurveCommand.ts`

## 2. 命令说明

### 功能概述

将选中的平面曲线沿其所在平面向内或向外等距偏移指定距离，生成一条平行的新曲线（支持自动处理尖角延伸/过渡）。

### 适用对象与入口

- **适用对象**：一条平面曲线（Curve）。
- **默认快捷键**：`O`。

### 操作步骤

1. 选中需要偏移的曲线，按 `O` 启动偏移曲线命令。
2. 在视口中拖动偏移手柄（`OffsetCurveGizmo`）实时控制偏移方向与距离，或按 `D` 直接输入偏移距离。
3. 按 `Enter` 或右键确认提交。

### 当前支持的快捷键与说明

- **命令内快捷键**：`D` 输入/调节偏移距离（`gizmo:offset-curve:distance`）。
- **与 Plasticity 的差异**：当前版本仅支持单条平面曲线偏移，不包含 Plasticity 的“边循环偏移（Offset Edge / Offset Face Loop）”与“面域偏移（Offset Region）”及双向偏移对话框。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { Y } from '../../util/Constants';
import * as visual from "../../visual_model/VisualModel";
import OffsetCurveFactory from "./OffsetContourFactory";
import { OffsetCurveGizmo } from "./OffsetCurveGizmo";

export class OffsetCurveCommand extends Command {
    async execute(): Promise<void> {
        const face = this.editor.selection.selected.faces.first;
        const curve = this.editor.selection.selected.curves.first;
        const edges = this.editor.selection.selected.edges;

        const offsetContour = new OffsetCurveFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        offsetContour.constructionPlane = this.editor.activeViewport?.constructionPlane;
        if (face !== undefined)
            offsetContour.face = face;
        if (curve !== undefined)
            offsetContour.curve = curve;
        if (edges.size > 0)
            offsetContour.edges = [...edges];

        const gizmo = new OffsetCurveGizmo(offsetContour, this.editor);
        gizmo.position.copy(offsetContour.center);
        gizmo.quaternion.setFromUnitVectors(Y, offsetContour.normal);
        gizmo.relativeScale.setScalar(0.8);

        gizmo.execute(d => {
            offsetContour.update();
        }).resource(this);
        gizmo.start('gizmo:offset-curve:distance');

        await this.finished;

        if (face !== undefined)
            this.editor.selection.selected.removeFace(face);
        if (curve !== undefined)
            this.editor.selection.selected.removeCurve(curve);

        const offset = await offsetContour.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(offset);
    }
}
```
