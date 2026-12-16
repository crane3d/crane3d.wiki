# CharacterCurveCommand

## 1. 命令名称

- **命令类名**：`CharacterCurveCommand`
- **工具栏提示**：Custom function
- **源文件路径**：`src/commands/character-curve/CharacterCurveCommand.ts`

## 2. 命令说明

### 功能概述

通过参数方程 $x(t), y(t), z(t)$ 生成三维数学参数曲线（如螺旋线、正弦波、利萨如曲线等），适合精确的程序化曲线造型。

### 适用对象与入口

- **适用对象**：无需预先选择对象。
- **触发方式**：通过命令面板启动（此为 Crane3D / 原生内核扩展命令，在 Plasticity 官方文档中无独立页面）。

### 操作步骤

1. 启动 `CharacterCurveCommand`，视口会立即使用默认参数方程预览曲线并打开参数对话框。
2. 在对话框中设置参数变量名、参数区间 `[tMin, tMax]` 以及 `xFunction`、`yFunction`、`zFunction` 表达式。
3. 实时观察视口中的曲线变化，点击确认或按 `Enter` 提交生成曲线。

### 当前支持的参数与选项

- `tMin` / `tMax`：参数 $t$ 的起始与结束值。
- `Argument name`：参数变量名（默认通常为 `t`）。
- `xFunction` / `yFunction` / `zFunction`：分别定义 X、Y、Z 坐标的数学表达式。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { CharacterCurveDialog } from "./CharacterCurveDialog";
import CharacterCurveFactory from "./CharacterCurveFactory";



export class CharacterCurveCommand extends Command {
    async execute(): Promise<void> {
        const character = new CharacterCurveFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        character.update(); // It has sensible defaults, so show something immediately

        const characterDialog = new CharacterCurveDialog(character, this.editor.signals);
        const dialog = characterDialog.execute(async (params) => {
            await character.update();
        }).resource(this);

        // Dialog OK/Cancel buttons trigger completion of the entire command.
        dialog.then(() => this.finish(), () => this.cancel());

        await this.finished;

        character.commit();
    }
}
```
