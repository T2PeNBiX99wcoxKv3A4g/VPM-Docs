# MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** 会在构建期间将 **目标** 引用指定的对象直接移动到虚拟形象根对象下。该组件可以放在虚拟形象中的任意位置；移动的是被引用的对象。

![MAEX Move To Root Of Reference 检视器](/modular-avatar-extensions/move-to-root-of-reference.png)

检视器显示一个 **引用** 分区，其中包含：

- **目标**：应当将其父级移动到虚拟形象根对象的对象，以 AvatarObjectReference 路径存储。
- **新路径**：`<avatar root name>/<target name>` 的只读预览（未解析到目标时显示 `None`）。
- 一个帮助框：尚未设置目标时显示 *“选择要移动到虚拟形象根对象的对象。”*，设置目标路径后显示 *“此对象将被移动到虚拟形象根对象：'{0}'”*，其中显示引用路径。

构建步骤是 **Resolving** 阶段中 `MoveToRootPass` 的一部分，位于 New Name 之后并在 `AnimatorServicesContext` 内执行。对于虚拟形象中的每个 Move To Root Of Reference 组件（包括未激活的组件）：

- 引用路径为空或缺失时，报告 **无效引用路径**（Invalid Reference Path）错误并跳过该组件。
- 使用 `AvatarRootTransform.Find` 从虚拟形象根对象查找该路径。如果找不到任何对象，则报告 **未找到引用路径**（Reference Path Not Found）错误（“Can't find anything at path '{0}'.”）并跳过该组件。
- 否则，为动画路径重映射器记录被引用对象当前的虚拟路径，然后将该对象重新设父级为虚拟形象根对象。

与 Move To Root 一样，该组件会在 PlatformFinish 时从构建后的虚拟形象中移除。它的引用会根据记录的路径解析，因此请让引用始终指向虚拟形象内部的对象。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
