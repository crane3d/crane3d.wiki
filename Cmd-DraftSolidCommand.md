# DraftSolidCommand

## 1. 命令名称

- **命令类名**：`DraftSolidCommand`
- **工具栏提示**：Draft solid
- **源文件路径**：`src/commands/translate/TranslateCommand.ts`

## 2. 命令说明

### 功能概述

对实体上的一个或多个面施加拔模斜度（绕旋转轴倾斜面），常用于注塑件、铸造件脱模斜度设计或直接倾斜实体侧面。当选中面后执行 `RotateCommand`（快捷键 `R`）时会自动分发到此命令。

### 适用对象与入口

- **适用对象**：实体上的一个或多个面（Face）。
- **触发方式**：选中面后按 `R`（通过 `RotateCommand` 自动调用）或在命令面板中执行。

### 操作步骤

1. 选中实体上需要拔模/倾斜的一个或多个面。
2. 启动命令后，在面上显示旋转 Gizmo。
3. 拖动旋转环或按 `X` / `Y` / `Z` 锁定旋转轴来倾斜选中的面，实时预览实体更新。
4. 按 `Enter` 或右键确认提交。

### 当前支持的交互与快捷键

- **轴向锁定**：`X` / `Y` / `Z` 锁定世界坐标轴，`R` 绕屏幕视向轴旋转。
- **模式切换**：`F` 切换至自由模式（`FreestyleDraftSolidCommand`），`V` 重新拾取旋转基准点（Pivot）。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { getKernel, HandleRef } from '../../kernel/index';
import Command from "../../command/Command";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { GConstructor } from "../../util/Util";
import * as visual from "../../visual_model/VisualModel";
import { DraftSolidFactory } from "../modifyface/DraftSolidFactory";
import { ActionFaceCommand } from "../modifyface/ModifyFaceCommand";
import { MoveControlPointCommand, RotateControlPointCommand, ScaleControlPointCommand } from "../modify_contour/ModifyContourCommand";
import { FreestyleDraftSolidCommand, FreestyleItemScaleCommand, FreestyleMoveItemCommand, FreestyleRotateItemCommand } from "./FreestyleTranslateCommand";
import { MoveDialog } from "./MoveDialog";
import { MoveGizmo } from './MoveGizmo';
import { MoveKeyboardGizmo } from "./MoveKeyboardGizmo";
import { ProjectingBasicScaleFactory } from "./ProjectCurveFactory";
import { RotateDialog } from "./RotateDialog";
import { RotateGizmo } from './RotateGizmo';
import { RotateKeyboardGizmo } from "./RotateKeyboardGizmo";
import { ScaleDialog } from "./ScaleDialog";
import { ScaleGizmo } from "./ScaleGizmo";
import { ScaleKeyboardGizmo } from "./ScaleKeyboardGizmo";
import { MoveEmptyFactory, RotateEmptyFactory, ScaleEmptyFactory } from "./TranslateEmptyFactory";
import { MoveItemFactory, RotateItemFactory } from './TranslateItemFactory';

export class DraftSolidCommand extends Command implements PivotCommand {
    choosePivot = false;

    async execute(): Promise<void> {
        const faces = [...this.editor.selection.selected.faces];
        const parent = faces[0].parentItem as visual.Solid;

        const face = faces[0];
        let midpoint = new THREE.Vector3();
        let normal = new THREE.Vector3(0, 0, 1);
        const solidRef = this.editor.db.lookupHandle?.(parent) ?? (this.editor.db.lookup(parent) as unknown);
        if (solidRef instanceof HandleRef) {
            const info = getKernel().queries.getFaceInfo(solidRef.raw, face.faceId ?? face.index);
            if (info.ok) {
                midpoint = new THREE.Vector3(...info.value.centroid);
                normal = new THREE.Vector3(...info.value.normalAtCentroid).normalize();
            }
        }

        const draft = new DraftSolidFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        draft.solid = parent;
        draft.faces = faces;
        draft.pivot = midpoint;
        draft.normal = normal;

        const gizmo = new RotateGizmo(draft, this.editor);
        const keyboard = new RotateKeyboardGizmo(this.editor);

        gizmo.execute(params => {
            draft.update();
        }).resource(this);

        await choosePivot.call(this, this.choosePivot, midpoint, draft, gizmo);
        keyboard.execute(onKeyPress(DraftSolidCommand, gizmo, FreestyleDraftSolidCommand).bind(this)).resource(this);

        await this.finished;

        await draft.commit();
    }
}
```
