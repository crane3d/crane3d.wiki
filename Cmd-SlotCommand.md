# SlotCommand

## 1. 命令名称

- **命令类名**：`SlotCommand`
- **工具栏提示**：Create a hole
- **源文件路径**：`src/commands/hole/SlotCommand.ts`

## 2. 命令说明

### 功能概述

在草图或参考位置创建标准工程槽口轮廓（矩形槽、球头槽或 T 型槽），可精确配置槽宽、槽深及底部尺寸参数。

### 适用对象与入口

- **适用对象**：无需预先选择对象（或选中草图位置）。
- **触发方式**：通过命令面板或草图工具栏启动。

### 操作步骤

1. 启动槽口命令并在视口中确定放置位置与方向。
2. 在 `SlotDialog` 中选择槽口类型（`Rect`、`Ball`、`T`）并设置宽度、深度、尾部角度及底部参数。
3. 按 `Enter` 或点击确认提交生成槽口轮廓。

### 当前支持的参数与选项

- `Type`（槽型）：`Rect`（矩形槽）、`Ball`（圆头/球头槽）、`T`（T 型槽）。
- `Width` / `Depth`：主槽宽度与深度。
- `Tail angle`：尾部倾斜角。
- `Bottom width` / `Bottom depth`：T 型槽或扩展槽底部的宽度与深度。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { FaceConstructionPlaneSnap } from "../../editor/snaps/ConstructionPlaneSnap";
import { FaceSnap } from "../../editor/snaps/Snaps";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import { PlaneSnap } from "../../editor/snaps/PlaneSnap";
import { SlotDialog as SlotDialog } from "./SlotDialog";
import { SlotFactory } from "./SlotFactory";

export class SlotCommand extends Command {
    async execute(): Promise<void> {
        const slot = new SlotFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        let dialog = new SlotDialog(slot, this.editor.signals);

        dialog.execute(params => {
            slot.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        let pointPicker = new PointPicker(this.editor);
        pointPicker.raycasterParams.Line2.threshold = 1;

        const { point: p1, info: { snap, orientation } } = await pointPicker.execute().resource(this);
        let faceSnap: FaceSnap;
        if (snap instanceof FaceSnap) faceSnap = snap;
        else if (snap instanceof FaceConstructionPlaneSnap) faceSnap = snap.faceSnap;
        else throw new Error("invalid snap");

        slot.p1 = p1;
        slot.face = faceSnap.view;
        slot.solid = faceSnap.view.parentItem;
        slot.orientation = orientation;

        pointPicker = new PointPicker(this.editor);
        pointPicker.straightSnaps.delete(AxisSnap.Y);
        pointPicker.addAxesAt(p1);
        pointPicker.restrictToPlane(PlaneSnap.from(p1, orientation))
        await pointPicker.execute(({ point: p2, info: { orientation } }) => {
            slot.p2 = p2;
            slot.update();
        }).resource(this);

        await this.finished;

        await slot.commit();
    }
}
```
