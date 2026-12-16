# FreestyleMirrorCommand

## 1. 命令名称

- **命令类名**：`FreestyleMirrorCommand`
- **源文件路径**：`src/commands/mirror/MirrorCommand.ts`

## 2. 命令说明

### 功能概述

自由模式镜像命令：通过点选两个点（或捕捉平面/边）自定义任意方向的镜像对称平面，对选中的实体或曲线执行镜像、切割及合并操作。

### 适用对象与入口

- **适用对象**：实体（Solid）或曲线（Curve）。
- **触发方式**：在 `MirrorCommand`（`Alt + X`）执行期间按 `F` 切换，或从命令面板启动。

### 操作步骤

1. 选中需要镜像的对象，按 `Alt + X` 启动镜像后按 `F` 进入自由镜像模式。
2. 在视口中点击确定镜像平面的起点与方向点（系统会显示辅助引导线与镜像预览）。
3. 在对话框中按需勾选是否沿镜像面切割或自动并集合并。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与选项

- **对话框选项**：
  - `Cut (Slice down mirror plane)`：沿镜像平面裁切原始实体。
  - `Union (Merge halves together)`：将原实体与镜像体自动布尔合并。
  - `Select curves or solids`：重新选择镜像对象。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command, { EditorLike } from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { AxisSnap } from "../../editor/snaps/AxisSnap";
import { ModifiesSelection } from "../../selection/SelectionDatabase";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { PhantomLineFactory } from '../line/LineFactory';
import { MirrorDialog } from "./MirrorDialog";
import { MirrorFactory, MultiSymmetryFactory, SymmetryFactory } from "./MirrorFactory";
import { MirrorGizmo } from "./MirrorGizmo";
import { MirrorKeyboardGizmo } from "./MirrorKeyboardGizmo";

export class FreestyleMirrorCommand extends Command {
    async execute(): Promise<void> {
        const mirror = MakeMirrorFactory(this.editor, this.editor.selection.selected).resource(this);
        mirror.origin = new THREE.Vector3();

        const dialog = new MirrorDialog(mirror, this.editor.signals);
        dialog.execute(async (params) => {
            await mirror.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const pointPicker = new PointPicker(this.editor);
        pointPicker.straightSnaps.delete(AxisSnap.Z);
        const { point: p1, info: { constructionPlane } } = await pointPicker.execute().resource(this);
        pointPicker.restrictToPlaneThroughPoint(p1);

        mirror.origin = p1;

        const line = new PhantomLineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        line.p1 = p1;

        await pointPicker.execute(({ point: p2 }) => {
            line.p2 = p2;
            line.update();

            mirror.normal = p2.clone().sub(p1).cross(constructionPlane.n).normalize();
            mirror.update();
        }).resource(this);

        line.cancel();

        await mirror.commit();
    }
}
```
