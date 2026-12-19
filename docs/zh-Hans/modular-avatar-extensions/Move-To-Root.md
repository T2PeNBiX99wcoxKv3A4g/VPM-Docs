# MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** 会在构建虚拟形象时，将携带该组件的对象直接移动到虚拟形象根对象下。该组件没有可编辑字段。

![MAEX Move To Root 检视器](/modular-avatar-extensions/move-to-root.png)

检视器显示一个只读的 **新路径** 字段。它显示 `<avatar root name>/<object name>`；如果对象还带有 **MAEX New Name** 组件且其 **新名称** 非空，则改为显示该新名称。只要检视器处于打开状态，该路径就会定期刷新。

构建步骤在 **Resolving** 阶段运行，位于 `MoveToRootPass` 中，在 New Name 步骤之后并在 NDMF 的 `AnimatorServicesContext` 内执行。该步骤会查找虚拟形象中的每个 **Move To Root** 组件，包括未激活对象上的组件。对于每个组件：

- 如果对象的父级已经是虚拟形象根对象，则不做任何操作。
- 否则，该步骤会用 `ObjectPathRemapper` 记录对象当前的虚拟路径，使以该对象为目标的动画剪辑继续跟随它，然后将对象重新设父级为虚拟形象根对象。对象保持其世界位置不变。

该组件本身会在 PlatformFinish 时移除。对应的 **Move To Root Of Reference** 组件由同一步骤处理（见下文）。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
