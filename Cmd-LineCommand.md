# LineCommand

## 1. 命令名称

- **命令类名**：`LineCommand`
- **工具栏提示**：Line
- **源文件路径**：`src/commands/curve/CurveCommand.ts`

## 2. 命令说明

### 功能概述

连续绘制直线段或多段折线草图；闭合折线会自动形成可拉伸的 2D 平面区域（Region）。

### 适用对象与入口

- **适用对象**：无需预先选择对象，绘制在当前构造平面或三维捕捉点上。
- **默认快捷键**：`Shift + A`。

### 操作步骤

1. 按 `Shift + A` 启动直线绘制命令。
2. 在视口中点击确定起点，移动光标并继续点击添加后续折线顶点（配合捕捉系统可锁定水平、垂直、切点、中点等）。
3. 绘制过程中可按 `Ctrl + Z` / `Cmd + Z` 撤销上一个顶点。
4. 点击起点闭合轮廓，或按 `Enter` / 右键结束开放折线绘制。

### 当前支持的快捷键

- `Ctrl + Z` / `Cmd + Z`：撤销上一个放置的顶点（`gizmo:line:undo`）。
- 支持使用 `CurveKeyboardGizmo` 切换线段/曲线段模式。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { PointSnap } from "../../editor/snaps/PointSnap";
import * as gk from '../../kernel/kernel';
import { Finish } from "../../util/Cancellable";
import * as visual from "../../visual_model/VisualModel";
import { CurveWithPreviewFactory } from "./CurveFactory";
import { CurveKeyboardEvent, CurveKeyboardGizmo, LineKeyboardGizmo } from "./CurveKeyboardGizmo";

export class CurveCommand extends Command {
    protected type = gk.SpaceType.Hermit3D;
    protected get keyboard() { return new CurveKeyboardGizmo(this.editor); };

    async execute(): Promise<void> {
        this.editor.layers.showControlPoints();
        this.ensure(() => this.editor.layers.hideControlPoints());

        const makeCurve = new CurveWithPreviewFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        makeCurve.type = this.type;
        makeCurve.constructionPlane = this.editor.activeViewport?.constructionPlane;

        const pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'weak';
        const keyboard = this.keyboard;
        keyboard.execute((e: CurveKeyboardEvent) => {
            switch (e.tag) {
                case 'type':
                    makeCurve.type = e.type;
                    makeCurve.update();
                    break;
                case 'undo':
                    pointPicker.undo();
                    makeCurve.undo();
                    makeCurve.update();
                    addSnaps(makeCurve, pointPicker);
                    break;
            }
        }).resource(this);

        while (true) {
            addSnaps(makeCurve, pointPicker);
            try {
                const { point, info: { snap } } = await pointPicker.execute(async ({ point, info: { snap } }) => {
                    makeCurve.preview.last = point;
                    makeCurve.preview.snap = snap;
                    if (makeCurve.preview.hasEnoughPoints)
                        await makeCurve.preview.update();
                }, { rejectOnFinish: true }).resource(this);
                if (makeCurve.wouldBeClosed(point)) {
                    makeCurve.closed = true;
                    throw new Finish();
                }
                makeCurve.push(point);
                makeCurve.snap = snap;
                makeCurve.update();
            } catch (e) {
                if (!(e instanceof Finish)) throw e;
                break;
            }
        }

        makeCurve.preview.cancel();
        const result = await makeCurve.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}

export class LineCommand extends CurveCommand {
    protected type = gk.SpaceType.Polyline3D;
    protected get keyboard() { return new LineKeyboardGizmo(this.editor); };
}
```
