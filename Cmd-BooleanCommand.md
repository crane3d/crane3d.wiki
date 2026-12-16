# BooleanCommand

## 1. 命令名称

- **命令类名**：`BooleanCommand`
- **工具栏提示**：Boolean
- **源文件路径**：`src/commands/boolean/BooleanCommand.ts`

## 2. 命令说明

### 功能概述

对实体执行布尔运算，支持**并集（Union）**、**差集（Difference）**与**交集（Intersect）**三种模式，将目标实体（Target）与工具实体（Tool）合并、相减或求交。

### 适用对象与入口

- **适用对象**：两个或多个实体（Solid）。
- **默认快捷键**：`Q`（在非 Gizmo 状态下）。

### 操作步骤

1. 选中目标实体（Target Bodies），按 `Q` 启动布尔命令（若未预先选择，可通过拾取器依次选择目标体与工具体）。
2. 选择一个或多个工具实体（Tool Bodies），视口会实时预览布尔结果。
3. 按 `Q`（并集）、`W`（差集）或 `E`（交集）切换运算类型；同时可通过内嵌的平移 Gizmo 实时微调工具体位置。
4. 在右侧对话框中按需勾选共面合并、相切边合并或保留工具体，按 `Enter` 或右键确认。

### 当前支持的参数与快捷键

- **对话框选项**：
  - `Select target bodies` / `Select tool bodies`：重新拾取目标实体或工具实体。
  - `Merge Coplanar faces`：合并结果中的共平面。
  - `Merge Tangent edges`：合并结果中的相切边。
  - `Keep Tools`：布尔完成后保留原始工具实体。
- **命令内快捷键**：
  - `Q`：并集（Union）；`W`：差集（Difference）；`E`：交集（Intersect）。
  - `X` / `Y` / `Z`、`Shift + X/Y/Z`、`G`：在布尔预览过程中实时移动工具体。
- **说明**：当前版本支持实体与实体间的布尔运算，不包含高级片体（Sheet）裁剪/保留双向结果的扩展模式。

## 3. 命令源代码

```ts
import * as THREE from "three";
import * as gk from '../../kernel/kernel';
import Command from "../../command/Command";
import { ObjectPicker } from "../../command/ObjectPicker";
import { SelectionMode } from "../../selection/SelectionModeSet";
import { CancellablePromise } from "../../util/CancellablePromise";
import * as visual from "../../visual_model/VisualModel";
import { MoveGizmo } from '../translate/MoveGizmo';
import { BooleanDialog } from "./BooleanDialog";
import { MultiBooleanFactory } from './BooleanFactory';
import { BooleanKeyboardGizmo } from "./BooleanKeyboardGizmo";

export class BooleanCommand extends Command {
    async execute(): Promise<void> {
        const { editor } = this;
        const boolean = new MultiBooleanFactory(editor.db, editor.materials, editor.signals);
        boolean.resource(this);

        const dialog = new BooleanDialog(boolean, editor.signals);
        const keyboard = new BooleanKeyboardGizmo(this.editor);
        const objectPicker = new ObjectPicker(this.editor);
        objectPicker.copy(this.editor.selection);

        dialog.execute(async (params) => {
            boolean.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        keyboard.execute(e => {
            let operationType;
            switch (e) {
                case 'union': operationType = gk.OperationType.Union; break;
                case 'difference': operationType = gk.OperationType.Difference; break;
                case 'intersect': operationType = gk.OperationType.Intersect; break;
                default: throw new Error('invalid case');
            }
            boolean.operationType = operationType;
            boolean.update();
            dialog.render();
        }).resource(this);

        GetTargetBodies: {
            const getTarget = dialog.prompt("Select target bodies", () => {
                return objectPicker.shift(SelectionMode.Solid, 1).resource(this)
            });
            const solids = await getTarget();
            boolean.targets = [...solids];

            dialog.replace("Select target bodies", () => {
                const objectPicker = new ObjectPicker(this.editor);
                objectPicker.selection.selected.add(boolean.targets);
                objectPicker.prohibit(boolean.tools);
                return objectPicker.execute(delta => {
                    const targets = [...objectPicker.selection.selected.solids];
                    boolean.targets = targets;
                    boolean.update();
                }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
            }, () => {
                boolean.targets = [];
                boolean.update();
            });
        }

        GetToolBodies: {
            let g: CancellablePromise<void> | undefined = undefined;
            const setToolsAndGizmo = async (tools: visual.Solid[]) => {
                const bbox = new THREE.Box3();
                for (const object of tools) bbox.expandByObject(object);
                bbox.getCenter(centroid);

                ReplaceGizmo: {
                    if (g === undefined) {
                        if (tools.length > 0) {
                            const gizmo = new MoveGizmo(boolean, editor);
                            gizmo.position.copy(centroid);
                            g = gizmo.execute(s => {
                                boolean.update();
                            }).resource(this);
                        }
                    } else if (tools.length === 0) {
                        g.finish();
                        g = undefined;
                        boolean.move = new THREE.Vector3();
                    }
                }

                boolean.tools = tools;
                await boolean.update();
                return true;
            }

            const set = await setToolsAndGizmo([...objectPicker.selection.selected.solids]);
            if (!set) await boolean.update();

            dialog.prompt("Select tool bodies", () => {
                const objectPicker = new ObjectPicker(this.editor);
                objectPicker.selection.selected.add(boolean.tools);
                objectPicker.prohibit(boolean.targets);
                return objectPicker.execute(async delta => {
                    await setToolsAndGizmo([...objectPicker.selection.selected.solids]);
                }, 1, Number.MAX_SAFE_INTEGER, SelectionMode.Solid).resource(this)
            }, () => setToolsAndGizmo([]))();
        }

        await this.finished;

        const results = await boolean.commit() as visual.Solid[];
        editor.selection.selected.add(results);
    }
}

const centroid = new THREE.Vector3();
```
