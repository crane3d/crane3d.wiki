# PolygonCommand

## 1. 命令名称

- **命令类名**：`PolygonCommand`
- **工具栏提示**：Regular polygon
- **源文件路径**：`src/commands/polygon/PolygonCommand.ts`

## 2. 命令说明

### 功能概述

通过指定中心点和半径绘制正多边形草图曲线（默认可实时增减边数），闭合后自动生成可拉伸的面域。

### 适用对象与入口

- **适用对象**：无需预先选择对象，绘制于当前构造平面或捕捉平面上。
- **触发方式**：通过左侧工具栏多边形图标或命令面板启动。

### 操作步骤

1. 启动正多边形命令，在视口中点击确定中心点。
2. 移动光标确定多边形大小与朝向。
3. 绘制过程中使用 `Shift + 滚轮向上/向下` 实时增加或减少边数，按 `V` 切换内接/外切模式。
4. 点击完成绘制。

### 当前支持的快捷键

- `Shift + 滚轮上`：增加顶点数/边数（`gizmo:polygon:add-vertex`）。
- `Shift + 滚轮下`：减少顶点数/边数（`gizmo:polygon:subtract-vertex`）。
- `V`：切换多边形模式（`gizmo:polygon:mode`）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import * as visual from "../../visual_model/VisualModel";
import { PolygonFactory } from "./PolygonFactory";
import { PolygonKeyboardGizmo } from "./PolygonKeyboardGizmo";


export class PolygonCommand extends Command {
    async execute(): Promise<void> {
        const polygon = new PolygonFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const keyboard = new PolygonKeyboardGizmo(this.editor);
        keyboard.execute(e => {
            switch (e) {
                case 'add-vertex':
                    polygon.vertexCount++;
                    break;
                case 'subtract-vertex':
                    polygon.vertexCount--;
                    break;
                case 'mode':
                    polygon.toggleMode();
                    break;
            }
            polygon.update();
        }).resource(this);

        const pointPicker = new PointPicker(this.editor);
        pointPicker.facePreferenceMode = 'strong';
        pointPicker.straightSnaps.delete(AxisSnap.Z);

        const { point, info: { snap } } = await pointPicker.execute().resource(this);
        polygon.center = point;
        pointPicker.restrictToPlaneThroughPoint(point, snap);

        await pointPicker.execute(({ point, info: { orientation } }) => {
            polygon.orientation = orientation;
            polygon.p2 = point;
            polygon.update();
        }).resource(this);

        const result = await polygon.commit() as visual.SpaceInstance<visual.Curve3D>;
        this.editor.selection.selected.addCurve(result);
    }
}
```
