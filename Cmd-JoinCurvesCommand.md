# JoinCurvesCommand

## 1. 命令名称

- **命令类名**：`JoinCurvesCommand`
- **工具栏提示**：Join curves
- **源文件路径**：`src/commands/curve/JoinCurvesCommand.ts`

## 2. 命令说明

### 功能概述

将两条或多条首尾相连（或端点重合）的开放曲线合并连接为一条连续的复合曲线；若首尾闭合，系统会自动识别并生成可拉伸的闭合面域（Region）。

### 适用对象与入口

- **适用对象**：两条或多条曲线（Curve）。
- **默认快捷键**：`J`。

### 操作步骤

1. 选中两条或多条相邻的曲线。
2. 按 `J` 立即执行合并，原有分段曲线将被替换为合并后的连续曲线并自动保持选中。

### 当前支持的说明

- 本命令立即执行并提交，无参数对话框。
- **与 Plasticity 的差异**：当前版本仅针对曲线合并（Join Curves），不包含片体缝合（Join Sheets）功能。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import * as visual from "../../visual_model/VisualModel";
import JoinCurvesFactory from './JoinCurvesFactory';

export class JoinCurvesCommand extends Command {
    async execute(): Promise<void> {
        const contour = new JoinCurvesFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        for (const curve of this.editor.selection.selected.curves)
            contour.push(curve);
        const results = await contour.commit() as visual.SpaceInstance<visual.Curve3D>[];
        this.editor.selection.selected.addCurve(results[0]);
    }
}
```
