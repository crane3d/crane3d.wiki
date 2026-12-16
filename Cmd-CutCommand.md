# CutCommand

## 1. 命令名称

- **命令类名**：`CutCommand`
- **工具栏提示**：Cut solid with curve
- **源文件路径**：`src/commands/boolean/CutCommand.ts`

## 2. 命令说明

### 功能概述

使用选定的曲线、面或实体作为切割工具（Cutters），将一个或多个目标实体（Target Bodies）分割为多个独立实体。

### 适用对象与入口

- **适用对象**：目标对象为实体（Solid）；切割工具可为曲线（Curve）、面（Face）或实体（Solid）。
- **默认快捷键**：`C`。

### 操作步骤

1. 选中待切割的目标实体，按 `C` 启动切割命令。
2. 点选一个或多个用作切割工具的曲线、面或实体。
3. 在对话框中按需勾选共面/相切边合并选项，确认预览无误后按 `Enter` 或右键提交。

### 当前支持的参数与选项

- **对话框选项**：
  - `Select target bodies`：重新选择被切割的目标实体。
  - `Select cutters`：重新选择切割工具对象。
  - `Merge Coplanar faces`：合并结果中的共平面。
  - `Merge Tangent edges`：合并结果中的相切边。
- **说明**：当前版本聚焦于实体分割，不包含 Plasticity 高级版中单独的“曲线切分曲线（Cut Curve）”扩展模式。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { SelectionMode } from "../../selection/SelectionModeSet";
import * as visual from "../../visual_model/VisualModel";
import { CutDialog } from "./CutDialog";
import { MultiCutFactory } from "./CutFactory";
import { CutGizmo } from "./CutGizmo";


export class CutCommand extends Command {
    async execute(): Promise<void> {
        const cut = new MultiCutFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        cut.constructionPlane = this.editor.activeViewport?.constructionPlane;

        const gizmo = new CutGizmo(cut, this.editor);
        const dialog = new CutDialog(cut, this.editor.signals);
        let objectPicker = new ObjectPicker(this.editor);
        objectPicker.copy(this.editor.selection);

        dialog.execute(async (params) => {
            await cut.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(async (params) => {
            await cut.update();
        }).resource(this);

        GetTargetBodies: {
            const getTarget = dialog.prompt("Select target bodies", () => {
                return objectPicker.slice(SelectionMode.Solid, 1, Number.MAX_SAFE_INTEGER).resource(this);
            });
            const solids = await getTarget();
            cut.solids = [...solids];

            dialog.replace("Select target bodies", () => {
                const objectPicker = new ObjectPicker(this.editor);
                objectPicker.selection.selected.add(cut.solids);
                return objectPicker.execute(delta => {
                    const solids = [...objectPicker.selection.selected.solids];
                    cut.solids = solids;
                    cut.update();
                }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this);
            }, () => {
                cut.solids = [];
                cut.update();
            });
        }

        GetCutters: {
            cut.curves = [...this.editor.selection.selected.curves];
            cut.surfaces = [...this.editor.selection.selected.faces];
            await cut.update();

            dialog.prompt("Select cutters", () => {
                const objectPicker = new ObjectPicker(this.editor);
                objectPicker.mode.set(SelectionMode.Curve, SelectionMode.Face);
                objectPicker.selection.selected.add(cut.faces);
                objectPicker.selection.selected.add(cut.curves);
                return objectPicker.execute(async (delta) => {
                    const selected = objectPicker.selection.selected;
                    cut.surfaces = [...selected.faces];
                    cut.curves = [...selected.curves];
                    cut.update();
                }, 1, Number.MAX_SAFE_INTEGER).resource(this);
            }, () => {
                cut.surfaces = []; cut.curves = [];
                cut.update();
            })();
        }

        objectPicker = new ObjectPicker(this.editor);
        objectPicker.mode.set(SelectionMode.Face, SelectionMode.Curve);

        await this.finished;

        const results = await cut.commit() as visual.Solid[];
        this.editor.selection.selected.addSolid(results[0]);
    }
}
```
