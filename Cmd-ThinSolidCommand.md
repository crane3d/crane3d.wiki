# ThinSolidCommand

## 1. 命令名称

- **命令类名**：`ThinSolidCommand`
- **源文件路径**：`src/commands/thin-solid/ShellCommand.ts`

## 2. 命令说明

### 功能概述

实体抽壳（Hollow）与片体加厚（Thicken）命令：将实心实体掏空为指定壁厚的空心壳体（若预先选中了实体上的一个或多个面，则会移除这些面形成开口壳体），或将片体加厚为实体。

### 适用对象与入口

- **适用对象**：实体（Solid，生成封闭空心体）或实体上的一个或多个面（Face，移除所选面生成开口壳体）。
- **触发方式**：选中实体或面后由 `ShellCommand` 自动调用，或在命令面板中直接执行。

### 操作步骤

1. 选中整个实体（封闭抽壳）或选中需要开口的一个或多个面（开口抽壳）。
2. 启动命令后，拖动视口中的厚度箭头（`FilletMagnitudeGizmo`）或在 `ThinSolidDialog` 中输入向内/向外壁厚。
3. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：`Thickness`（`thickness1` / `thickness2`，分别控制向内与向外两个方向的壁厚）。
- **命令内快捷键**：`D` 直接输入/调节壁厚（`gizmo:thin-solid:thickness`）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command from "../../command/Command";
import { MultilineCommand } from "../curve/MultilineCommand";
import { FilletMagnitudeGizmo } from '../fillet/FilletGizmo';
import { OffsetFaceGizmo } from "../modifyface/OffsetFaceGizmo";
import { ThinSolidDialog } from "./ThinSolidDialog";
import { ThinSolidFactory } from "./ThinSolidFactory";

export class ThinSolidCommand extends Command {
    async execute(): Promise<void> {
        const thin = new ThinSolidFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        let face;
        if (this.editor.selection.selected.faces.size > 0) {
            const faces = [...this.editor.selection.selected.faces];
            face = faces[0];
            const solid = face.parentItem;
            thin.solid = solid;
            thin.faces = faces;
        } else {
            const solid = this.editor.selection.selected.solids.first;
            thin.solid = solid;
            face = solid.faces.get(0);
        }

        const gizmo = new FilletMagnitudeGizmo("thin-solid:thickness", this.editor);
        const dialog = new ThinSolidDialog(thin, this.editor.signals);

        dialog.execute(async (params) => {
            gizmo.render(params.thickness1);
            await thin.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        const { point, normal } = OffsetFaceGizmo.placement(this.editor.db.lookupTopologyItem(face));
        gizmo.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), normal);
        gizmo.position.copy(point);

        gizmo.execute(thickness => {
            thin.thickness1 = thickness;
            dialog.render();
            thin.update();
        }).resource(this);

        await this.finished;

        await thin.commit();
    }
}
```
