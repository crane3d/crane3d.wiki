# TrimCommand

## 1. 命令名称

- **命令类名**：`TrimCommand`
- **工具栏提示**：Cut off line segments at intersections of curves
- **源文件路径**：`src/commands/curve/TrimCommand.ts`

## 2. 命令说明

### 功能概述

裁剪草图曲线：点击相交曲线上的多余线段，将其精确裁剪到与邻近曲线的交点处，快速清理草图轮廓。

### 适用对象与入口

- **适用对象**：场景中存在交点的平面曲线（Curve）。
- **默认快捷键**：`T`。

### 操作步骤

1. 按 `T` 启动裁剪命令（无需预先选择曲线）。
2. 将鼠标悬停在相交曲线上要裁掉的区段，点击即可将其裁剪删除；可连续点击裁剪多段曲线。
3. 按 `Enter` 或右键完成提交；按 `Esc` 取消。

### 当前支持的选项与说明

- 对话框提供 `Select curve segments` 提示状态，支持连续点选多条待裁剪区段。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { ObjectPicker } from '../../command/ObjectPicker';
import { SelectionMode } from "../../selection/SelectionModeSet";
import { TrimDialog } from './TrimDialog';
import TrimFactory from "./TrimFactory";

export class TrimCommand extends Command {
    async execute(): Promise<void> {
        const dialog = new TrimDialog({}, this.editor.signals);

        dialog.execute(async (params) => {
        }).resource(this).then(() => this.finish(), () => this.cancel());

        this.editor.layers.showFragments();
        this.ensure(() => this.editor.layers.hideFragments());

        const objectPicker = new ObjectPicker(this.editor);
        objectPicker.mode.set(SelectionMode.Curve);
        objectPicker.raycasterParams.Line2.threshold = 30;

        const selected = await dialog.prompt("Select curve segments", () => {
            return objectPicker.execute(delta => {
            }).resource(this);
        })();

        const factory = new TrimFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        factory.fragments = [...selected.curves];
        await factory.commit();

        this.editor.enqueue(new TrimCommand(this.editor), false);
    }
}
```
