# Editor Only

**MAEX Editor Only** 标记编辑器辅助对象，并从构建中移除其 Bone Proxy 和约束。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Editor Only** 添加。

![MAEX Editor Only 检视器](/modular-avatar-extensions/editor-only.png)

该组件没有字段，只有一个信息框：*此对象将被标记为仅编辑器对象，所有 Bone Proxy 和约束都会被移除。如果你希望在构建期间移除此对象，请将其标签改为 'EditorOnly'。*

**构建行为**

`EditorOnlyPass` 在 **Generating** 阶段运行，位于 Modular Avatar 之前。对于虚拟形象根对象下的每个 **MAEX Editor Only**（包括未激活对象），它会从同一个 GameObject 上移除以下组件：

- Modular Avatar 的 `ModularAvatarBoneProxy`
- 本包的约束包装器（`ModularAvatarExtensionsConstraintBase`）
- VRChat 约束组件（`VRCConstraintBase`），在存在 VRChat SDK 时
- Unity 约束组件（`IConstraint`），例如内置约束

该步骤不会删除 GameObject、其子级或其渲染器，也不会更改其标签。如果希望对象从构建中移除，请为其添加 `EditorOnly` 标签。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
