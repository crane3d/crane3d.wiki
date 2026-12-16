# ActionFaceCommand

## 1. 命令名称

- **命令类名**：`ActionFaceCommand`
- **工具栏提示**：Move face
- **源文件路径**：`src/commands/modifyface/ModifyFaceCommand.ts`

## 2. 命令说明

### 功能概述

直接平移（移动）实体上的一个或多个选中面，并由几何内核自动延伸或裁剪相邻面以保持实体拓扑完整。当选中面后执行 `MoveCommand`（快捷键 `G`）时，系统会自动分发到此命令。

### 适用对象与入口

- **适用对象**：实体（Solid）上的一个或多个面（Face）。
- **触发方式**：选中面后按 `G`（通过 `MoveCommand` 自动调用）或在命令面板中执行。

### 操作步骤

1. 在面选择模式下选中实体上的一个或多个面。
2. 启动命令后，在首个选中面的质心位置会显示平移 Gizmo。
3. 拖动 Gizmo 箭头、平面手柄或使用快捷键约束方向，将面平移到目标位置。
4. 按 `Enter` 或右键确认提交；按 `Esc` 取消。

### 当前支持的交互与快捷键

- **轴向与平面约束**：`X` / `Y` / `Z` 锁定单轴，`Shift + Z` / `Shift + X` / `Shift + Y` 锁定 XY / YZ / XZ 平面，`G` 沿屏幕平面移动。
- **模式切换**：`F` 切换自由模式（Freestyle），`V` 重新设置基准点（Pivot）。
- **说明**：当前版本不包含对话框数值输入，操作通过平移 Gizmo 与键盘轴向约束完成。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from "../../kernel/index";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { Quasimode } from "../../command/Quasimode";
import { SelectionMode } from "../../selection/SelectionModeSet";
import * as visual from "../../visual_model/VisualModel";
import { MoveGizmo } from "../translate/MoveGizmo";
import { ActionFaceFactory, PurifyFaceFactory } from "./ModifyFaceFactory";
import { FilletFaceFactory } from "./ModifyFaceFactory";
import { OffsetFaceDialog } from "./OffsetFaceDialog";
import { MultiOffsetFactory } from "./OffsetFaceFactory";
import { OffsetFaceGizmo } from "./OffsetFaceGizmo";
import { OffsetFaceKeyboardGizmo } from "./OffsetFaceKeyboardGizmo";
import { RefilletGizmo } from "./RefilletGizmo";

export class ActionFaceCommand extends Command {
    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const parent = faces[0].parentItem as visual.Solid;
        const face = faces[0];

        const actionFace = new ActionFaceFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        actionFace.solid = parent;
        actionFace.faces = faces;

        let point = new THREE.Vector3();
        const solidRef = this.editor.db.lookupHandle?.(parent) ?? (this.editor.db.lookup(parent) as unknown);
        if (solidRef instanceof HandleRef) {
            const info = getKernel().queries.getFaceInfo(solidRef.raw, face.faceId ?? face.index);
            if (info.ok) point = new THREE.Vector3(...info.value.centroid);
        }
        const gizmo = new MoveGizmo(actionFace, this.editor);
        gizmo.position.copy(point);

        await gizmo.execute(async (delta) => {
            await actionFace.update();
        }).resource(this);

        await actionFace.commit();
    }
}
```
