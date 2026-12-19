# MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** 会在虚拟形象构建期间重命名对象，同时让动画剪辑继续指向重命名后的对象。

![MAEX New Name 检视器](/modular-avatar-extensions/new-name.png)

检视器包含一个 **设置** 分区，其中有：

- **新名称**：要赋予对象的名称（`newName`）。其工具提示为 *“此对象的新名称”*。如果该字段留空，在编辑器中验证组件时会用对象当前的名称填充它。
- **在检视器中更改**：一个名为 **在检视器中更改** 的开关（`changeOnInspector`），工具提示为 *“在检视器中更改名称”*。开启时，在编辑器中更改 **新名称** 也会立即重命名场景对象，并记录为可撤销操作（“Change Object Name”），同时将对象和组件标记为已修改。关闭时，名称只在构建期间更改。

字段下方是一行预览，由两个禁用的对象字段组成：当前对象、一个箭头，以及第二个字段，其标签为 **新名称** 的值。

构建步骤是 **Resolving** 阶段中的 `NewNamePass`，在 `MoveToRootPass` 之前并在 `AnimatorServicesContext` 内执行。它会查找虚拟形象中的每个 New Name 组件，包括未激活对象上的组件。**新名称** 为空的组件会报告 *“尚未设置新名称。”* 并被跳过。对于其他组件，该步骤会先用 `ObjectPathRemapper` 记录对象当前的虚拟路径，然后再赋予新名称。先记录路径可以让动画剪辑在重命名后继续跟随对象，而不是继续指向旧路径。该组件在 PlatformFinish 时移除。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
