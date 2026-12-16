# ExtrudeCommand

## 1. 命令名称

- **命令类名**：`ExtrudeCommand`
- **工具栏提示**：Extrude
- **源文件路径**：`src/commands/extrude/ExtrudeCommand.ts`

## 2. 命令说明

### 功能概述

拉伸命令：将选中的闭合平面区域（Region）、实体面（Face）或开放/闭合曲线（Curve）沿法向或自定义方向拉伸，生成新实体/曲面，或直接与现有实体执行布尔加/减/交运算。

### 适用对象与入口

- **适用对象**：闭合面域（Region）、实体面（Face）、曲线（Curve）。支持同时选择多个面或面域进行批量拉伸。
- **默认快捷键**：`E`。

### 操作步骤

1. 选中要拉伸的面域、面或曲线，按 `E` 启动拉伸命令。
2. 拖动视口中的双向拉伸箭头控制拉伸距离（支持正反两个方向），或拖动拔模手柄调整拔模角。
3. 当拉伸结果与现有实体相交时，可按 `Q` / `W` / `E` / `R` 实时切换布尔模式，或按 `F` 进入自由方向拉伸。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Distance`（`distance1` / `distance2`）：正向与反向拉伸距离。
  - `Race (angle)`（`race1` / `race2`）：正向与反向拔模角度。
  - `Thickness`（`thickness1` / `thickness2`）：薄壁拉伸厚度。
  - `Select target bodies`：手动指定参与布尔运算的目标实体。
- **命令内快捷键**：
  - `D`：拉伸距离；`A` / `S`：正/反向拔模角；`T`：壁厚。
  - `Q`（并集）、`W`（差集）、`E`（交集）、`R`（新建实体）。
  - `F`：自由方向拉伸（Freestyle）；`V`：重新设定基准点。

## 3. 命令源代码

```ts
import * as THREE from "three";
import Command, { EditorLike } from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { Y, Z } from "../../util/Constants";
import * as visual from "../../visual_model/VisualModel";
import { MultiBooleanFactory } from "../boolean/BooleanFactory";
import { PossiblyBooleanKeyboardGizmo } from "../boolean/BooleanKeyboardGizmo";
import { PhantomLineFactory } from "../line/LineFactory";
import { ExtrudeDialog } from "./ExtrudeDialog";
import { CurveExtrudeFactory, FaceExtrudeFactory, MultiExtrudeFactory, PossiblyBooleanExtrudeFactory, RegionExtrudeFactory } from "./ExtrudeFactory";
import { ExtrudeGizmo } from "./ExtrudeGizmo";
import { ExtrudeKeyboardGizmo } from "./ExtrudeKeyboardGizmo";

export class ExtrudeCommand extends Command {
    point?: THREE.Vector3;

    async execute(): Promise<void> {
        const { selection: { selected } } = this.editor;

        const extrude = ExtrudeFactory(this.editor).resource(this);

        const gizmo = new ExtrudeGizmo(extrude, this.editor);
        const booleanKeyboard = new PossiblyBooleanKeyboardGizmo("extrude", this.editor);
        const directionKeyboard = new ExtrudeKeyboardGizmo(this.editor);
        const dialog = new ExtrudeDialog(extrude, this.editor.signals);

        booleanKeyboard.prepare(extrude).resource(this);
        directionKeyboard.execute(onKeyPress(extrude, gizmo, dialog).bind(this)).resource(this);

        gizmo.position.copy(this.point ?? extrude.center);
        gizmo.quaternion.setFromUnitVectors(Y, extrude.direction);

        gizmo.execute(async params => {
            await extrude.update();
            booleanKeyboard.toggle(extrude.isOverlapping);
            dialog.render();
        }).resource(this);

        dialog.execute(params => {
            gizmo.render(params);
            extrude.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        dialog.prompt("Select target bodies", () => {
            const objectPicker = new ObjectPicker(this.editor);
            objectPicker.selection.selected.add(extrude.targets);
            return objectPicker.execute(async delta => {
                const targets = [...objectPicker.selection.selected.solids];
                extrude.targets = targets;
                await extrude.update();
                booleanKeyboard.toggle(extrude.isOverlapping);
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
        }, async () => {
            extrude.targets = [];
            await extrude.update();
            booleanKeyboard.toggle(extrude.isOverlapping);
        });

        await this.finished;

        const results = await extrude.commit() as visual.Solid[];
        selected.add(results);

        for (const face of selected.faces) { selected.removeFace(face) }
        for (const region of selected.regions) { selected.removeRegion(region) }
    }
}

function ExtrudeFactory(editor: EditorLike) {
    const { db, materials, signals, selection: { selected } } = editor;

    const factories = [];
    const targets = [...selected.solids];
    for (const region of selected.regions) {
        const phantom = new RegionExtrudeFactory(db, materials, signals);
        phantom.regions = [region];
        factories.push(phantom);
    }
    const faceParents = new Set<visual.Solid>();
    for (const face of selected.faces) {
        const phantom = new FaceExtrudeFactory(db, materials, signals);
        phantom.face = face;
        faceParents.add(face.parentItem);
        factories.push(phantom);
    }
    for (const curve of selected.curves) {
        const phantom = new CurveExtrudeFactory(db, materials, signals);
        phantom.curves = [curve];
        factories.push(phantom);
    }
    const phantom = new MultiExtrudeFactory(factories);
    const bool = new MultiBooleanFactory(db, materials, signals);
    const extrude = new PossiblyBooleanExtrudeFactory(bool, phantom);
    extrude.targets = [...faceParents, ...targets];
    return extrude;
}

export function onKeyPress(factory: PossiblyBooleanExtrudeFactory, gizmo: ExtrudeGizmo, dialog: ExtrudeDialog) {
    return async function (this: Command, s: string) {
        switch (s) {
            case 'pivot': {
                gizmo.disable();
                const pointPicker = new PointPicker(this.editor);
                await pointPicker.execute(({ point: pivot, info: { snap } }) => {
                    const { orientation } = snap.project(pivot);
                    factory.direction = Z.clone().applyQuaternion(orientation);
                    gizmo.position.copy(pivot);
                    gizmo.quaternion.copy(orientation).multiply(Y2Z);
                }).resource(this);
                gizmo.enable();
                break;
            }
            case 'free':
                const editor = this.editor;
                const line = new PhantomLineFactory(editor.db, editor.materials, editor.signals).resource(this);
                const pointPicker = new PointPicker(editor);
                const center = factory.center;
                pointPicker.addAxesAt(center);
                gizmo.disable();
                line.p1 = center;
                await pointPicker.execute(({ point: p2 }) => {
                    line.p2 = p2;
                    const delta = p2.clone().sub(center);
                    factory.distance1 = delta.length();
                    factory.direction = delta.normalize();
                    line.update();
                    factory.update();
                    dialog.render();
                    gizmo.quaternion.copy(new THREE.Quaternion().setFromUnitVectors(Y, factory.direction));
                    gizmo.render(factory);
                }).resource(this);
                line.cancel();
                gizmo.enable();
        }
    }
}

const Y2Z = new THREE.Quaternion().setFromUnitVectors(Y, Z);
```
