# CurveCommand

## 1. 命令名称

- **命令类名**：`CurveCommand`
- **工具栏提示**：Curve
- **源文件路径**：`src/commands/curve/CurveCommand.ts`

## 2. 命令说明

### 功能概述

通过连续放置控制点或插值点绘制自由曲线，支持在绘制过程中实时切换曲线数学类型（Hermite、Bezier、NURBS、Cubic Spline）。

### 适用对象与入口

- **适用对象**：无需预先选择对象，绘制于当前构造平面或三维捕捉点上。
- **默认快捷键**：`Shift + S`。

### 操作步骤

1. 按 `Shift + S` 启动曲线绘制命令。
2. 在视口中依次点击放置曲线控制点（可使用捕捉系统精确定位）。
3. 绘制过程中可按数字键 `1`–`4` 切换曲线类型，按 `Ctrl + Z` / `Cmd + Z` 撤销上一个控制点。
4. 按 `Enter` 或右键完成曲线绘制；点击首点可闭合曲线。

### 当前支持的曲线类型与快捷键

- `1`：Hermite 样条（`gizmo:curve:hermite`）。
- `2`：Bezier 曲线（`gizmo:curve:bezier`）。
- `3`：NURBS 控制点曲线（`gizmo:curve:nurbs`）。
- `4`：三次样条（Cubic Spline，`gizmo:curve:cubic-spline`）。
- `Ctrl + Z` / `Cmd + Z`：撤销上一个放置的点。
- **说明**：当前版本将控制点曲线（Control Point Curve）与样条曲线（Spline Curve）统一集成在此命令中通过快捷键切换。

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
```
