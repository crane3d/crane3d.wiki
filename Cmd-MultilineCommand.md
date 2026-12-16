# MultilineCommand

## 1. 命令名称

- **命令类名**：`MultilineCommand`
- **源文件路径**：`src/commands/curve/MultilineCommand.ts`

## 2. 命令说明

### 功能概述

将选中的开放曲线沿两侧等距加宽为一条封闭的带状轮廓（槽形轮廓），可自定义半宽（Radius）以及起点与终点的端帽形状（圆弧或直线封口）。当选中曲线后执行 `ShellCommand` 时会自动分发到此命令。

### 适用对象与入口

- **适用对象**：一条开放曲线（Curve）。
- **触发方式**：选中曲线后从命令面板启动，或通过 `ShellCommand` 自动调用。

### 操作步骤

1. 选中一条需要加宽为封闭槽形的曲线。
2. 启动命令后，视口立即预览双侧偏移并封口后的闭合轮廓，同时弹出 `MultilineDialog`。
3. 在对话框中设置偏移半径及起止端帽样式（圆弧 `Arc` 或平直 `Linear`）。
4. 按 `Enter` 或点击确认提交。

### 当前支持的参数与选项

- `Radius`：曲线向两侧偏移的半径（半宽）。
- `Beginning Tip`（起点端帽）：`Arc`（半圆弧封口）或 `Linear`（直线平口）。
- `End Tip`（终点端帽）：`Arc`（半圆弧封口）或 `Linear`（直线平口）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { MultilineDialog } from '../multiline/MultilineDialog';
import MultilineFactory from '../multiline/MultilineFactory';


export class MultilineCommand extends Command {
    async execute(): Promise<void> {
        const curve = this.editor.selection.selected.curves.first;
        const factory = new MultilineFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        factory.curve = curve;

        const dialog = new MultilineDialog(factory, this.editor.signals);

        await factory.update();

        dialog.execute(params => {
            factory.update();
        }).resource(this).then(() => this.finish(), () => this.cancel());

        await this.finished;

        await factory.commit();
    }
}
```
