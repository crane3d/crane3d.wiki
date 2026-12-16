# ExtensionShellCommand

## 1. 命令名称

- **命令类名**：`ExtensionShellCommand`
- **工具栏提示**：Extend face
- **源文件路径**：`src/commands/extend/ExtensionCommand.ts`

## 2. 命令说明

### 功能概述

延伸片体（Extend Sheet）：沿边界边将开放片体或曲面的边缘向外延伸指定距离，支持按相切或沿原曲面自然延展。

### 适用对象与入口

- **适用对象**：实体/片体上的开放边界边（Edge）。
- **触发方式**：选中片体边界边后从命令面板或上下文建议菜单启动。

### 操作步骤

1. 选中片体的一条或多条开放边界边。
2. 启动命令后，视口中出现延伸拖动 Gizmo 与参数对话框。
3. 拖动 Gizmo 或在对话框中输入 `Distance`（延伸距离），并选择延伸类型（`Tangent` 或 `Same`）。
4. 按 `Enter` 或右键确认提交。

### 当前支持的参数与选项

- `Type`（延伸方式）：
  - `Tangent`：沿边界切线方向线性/相切延伸。
  - `Same`：沿原曲面几何定义自然延展。
- `Distance`：延伸距离。
- **说明**：当前版本仅支持片体/曲面延伸，不支持单条草图曲线延伸（Extend Curve）。

## 3. 命令源代码

```ts
import Command from "../../command/Command";
import { ExtensionShellDialog } from "./ExtensionShellDialog";
import ExtensionShellFactory from "./ExtensionShellFactory";
import { ExtensionShellGizmo } from "./ExtensionShellGizmo";

export class ExtensionShellCommand extends Command {
    async execute(): Promise<void> {
        const extension = new ExtensionShellFactory(this.editor.db, this.editor.materials, this.editor.signals).resource(this);
        extension.faces = [...this.editor.selection.selected.faces];
        extension.edges = [...this.editor.selection.selected.edges];

        const dialog = new ExtensionShellDialog(extension, this.editor.signals);
        const gizmo = new ExtensionShellGizmo("extension-shell:distance", this.editor);

        dialog.execute(async (params) => {
            await extension.update();
            gizmo.render(params.distance);
        }).resource(this).then(() => this.finish(), () => this.cancel());

        gizmo.execute(distance => {
            extension.distance = distance;
            extension.update();
            dialog.render();
        }).resource(this);

        await this.finished;

        extension.commit();
    }
}
```
