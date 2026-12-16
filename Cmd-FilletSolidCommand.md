# FilletSolidCommand

## 1. 命令名称

- **命令类名**：`FilletSolidCommand`
- **工具栏提示**：Fillet
- **源文件路径**：`src/commands/fillet/FilletCommand.ts`

## 2. 命令说明

### 功能概述

对实体的一条或多条边创建**圆角（Fillet）**或**倒角（Chamfer）**，支持双向不对称距离、圆锥截面系数（Conic）、变截面/拐角处理及相切链自动扩展。

### 适用对象与入口

- **适用对象**：实体（Solid）上的一条或多条边（Edge）。
- **默认快捷键**：`B`。

### 操作步骤

1. 在边选择模式下选中实体的一条或多条边，按 `B` 启动圆角/倒角命令。
2. 拖动视口中的黄色手柄调节圆角半径（向内/外拖动或按 `C` 切换为倒角模式，按 `D` 切回圆角模式）。
3. 如需在命令中继续增选边，按 `V` 或点击对话框中的 `Select edges`。
4. 按需调整对话框中的截面形状与拐角参数，按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **对话框参数**：
  - `Distance`（`distance1` / `distance2`）：对称或不对称圆角/倒角距离。
  - `Conic`：圆锥曲线系数（控制圆角截面饱满度）。
  - `Length`（`begLength` / `endLength`）：起止端长度控制。
  - `Form`（截面形态）：`Fillet`（标准圆角）或 `Span`（弦宽控制）。
  - `Corner`（拐角处理）：`Pointed`、`Uniform`、`Sharp`。
  - `Selection`：`Add tangent edges`（自动串联相切边）、`Select edges`（增选边）。
  - `Boundary`（边界延展策略）：`Neutral`、`Negative`、`Positive`。
- **命令内快捷键**：
  - `D`：圆角距离；`C`：切换倒角（Chamfer）；`A`：角度；`V`：继续拾取边。
- **说明**：当前版本不支持 Plasticity 的“变半径圆角控制点（Variable Fillet）”和“G2 曲率连续曲线圆角（Fillet Curve，曲线顶点圆角请使用 `ModifyContourCommand`）”。

## 3. 命令源代码

```ts
import * as THREE from "three";
import { Mode } from "../../command/AbstractGizmo";
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { PointPicker } from "../../command/point-picker/PointPicker";
import { Quasimode } from "../../command/Quasimode";
import { HasSelection } from "../../selection/SelectionDatabase";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { CancellablePromise } from "../../util/CancellablePromise";
import * as visual from "../../visual_model/VisualModel";
import { FilletDialog } from "./FilletDialog";
import { MultiFilletFactory } from './FilletFactory';
import { FilletSolidGizmo } from './FilletGizmo';
import { ChamferAndFilletKeyboardGizmo } from "./FilletKeyboardGizmo";

export class FilletSolidCommand extends Command {
    point?: THREE.Vector3;

    async execute(): Promise<void> {
        const fillet = new MultiFilletFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);

        const keyboard = new ChamferAndFilletKeyboardGizmo(this.editor);
        const dialog = new FilletDialog(fillet, this.agent, this.editor.signals);
        let gizmo = new FilletSolidGizmo(fillet, this.editor, this.point);

        const objectPicker = new ObjectPicker(this.editor);
        objectPicker.copy(this.editor.selection);
        const quasiPicker = new ObjectPicker(this.editor, objectPicker.selection, 'viewport-selector[quasimode]');
        const quasimode = new Quasimode("modify-selection", this.editor, fillet, quasiPicker);

        dialog.execute(async (params) => {
            gizmo.toggle(fillet.mode);
            keyboard.toggle(fillet.mode);
            gizmo.render(params.distance1);
            await fillet.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        let g: CancellablePromise<void> | undefined;
        let p: CancellablePromise<HasSelection> | undefined;
        let q: CancellablePromise<void> | undefined;

        const stopPicker = () => { p?.finish(); p = undefined }
        const stopGizmo = () => { g?.finish(); g = undefined }
        const stopQuazimode = () => { q?.finish(); q = undefined }

        const startGizmo = () => {
            if (g !== undefined) {
                gizmo.showEdges();
                return;
            }
            gizmo = new FilletSolidGizmo(fillet, this.editor, this.point);
            g = gizmo.execute(async params => {
                keyboard.toggle(fillet.mode);
                gizmo.toggle(fillet.mode);
                dialog.toggle(fillet.mode);
                dialog.render();
                if (Math.abs(params.distance1) > 0) {
                    stopPicker();
                    startQuazimode();
                }
                await fillet.update();
            }).resource(this);
            gizmo.showEdges();
        }

        const startQuazimode = () => {
            if (q !== undefined) return;
            q = quasimode.execute(delta => {
                fillet.edges = [...quasiPicker.selection.selected.edges];
                gizmo.showEdges();
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.CurveEdge).resource(this);
        }

        const startPicker = ()  => {
            if (p !== undefined) return;
            p = objectPicker.execute(async delta => {
                fillet.edges = [...objectPicker.selection.selected.edges];
                startGizmo();
                fillet.update();
            }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.CurveEdge).resource(this);
            return p;
        }

        fillet.edges = [...this.editor.selection.selected.edges];
        if (fillet.edges.length > 0) startGizmo();

        if (this.agent == 'user') {
            dialog.prompt("Select edges", () => {
                stopQuazimode();
                startPicker();
                return p!;
            }, () => {
                stopGizmo();
                stopQuazimode();
                objectPicker.selection.selected.removeAll();
                fillet.edges = [];
                fillet.distance1 = fillet.distance2 = 0;
                dialog.render();
                fillet.update();
            })();
        }
        // fillet.start();

        const variable = new PointPicker(this.editor);
        const restriction = variable.restrictToEdges(fillet.edges);
        variable.raycasterParams.Line2.threshold = 200;
        variable.raycasterParams.Points.threshold = 50;
        keyboard.execute(async (s) => {
            switch (s) {
                case 'add':
                    const { point } = await variable.execute().resource(this);
                    const { view } = restriction.match;
                    const model = this.editor.db.lookupTopologyItem(view);
                    const t = restriction.match.t(point);
                    const fn = fillet.functions.get(view.simpleName)!;
                    const added = gizmo.addVariable(point, model, t);
                    added.execute(async (delta) => {
                        fn.InsertValue(t, delta);
                        await fillet.update();
                    }, Mode.Persistent).resource(this);
                    break;
            }
        }).resource(this);

        await this.finished;

        const results = await fillet.commit() as visual.Solid[];
        this.editor.selection.selected.add(results);
    }
}
```
