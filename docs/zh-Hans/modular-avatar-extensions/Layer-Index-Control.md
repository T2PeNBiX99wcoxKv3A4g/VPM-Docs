# MAEX Layer Index Control

**Layer Index Control** 是一个 Animator 状态机行为，而不是 GameObject 组件：请通过 Animator 层状态机上的 **Add Behaviour** 菜单添加，而不是通过 **Add Component**。它会在虚拟形象构建所处理的控制器中将该层移动到选定的索引。它的类是一个 `StateMachineBehaviour`，因此由对应的构建步骤消耗并移除，而不是由 PlatformFinish 的组件清理逻辑移除。

![MAEX Layer Index Control 检视器](/modular-avatar-extensions/layer-index-control.png)

检视器（当选中某层的该行为时，也会嵌入 Unity 的 Animator 状态机检视器中）包含：

| 控件 | 用途 |
| --- | --- |
| 移到顶部 | 将 **图层索引** 设为 0。 |
| 上移 | 递减 **图层索引**，最小到 0。 |
| 下移 | 递增 **图层索引**。 |
| 图层索引 | 构建期间将该层移动到的目标图层索引（0 为最顶层）。 |

三个按钮都会记录撤销，并应用于所有选中的控件。信息框显示 *“构建期间，此行为所附加的动画层会被移动到选定的图层索引。”* 下方的提示显示 *“请将此行为附加到层的状态机。索引 0 是最顶层；超出图层数量范围的索引会被限制到最近的有效索引。”*

构建步骤是 `LayerIndexControlPass`，它在 **Optimizing** 阶段运行，位于 **Modular Avatar 之后**。它仅在 VRChat 虚拟形象下编译并启用（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`），并使用 `AnimatorServicesContext`。对于 Modular Avatar 构建的每个不同控制器：

- 它会扫描每个层的状态机以查找 `ModularAvatarExtensionsLayerIndexControl` 行为。如果某一层有多个，则记录一条非致命的 **多个图层索引控件**（Multiple Layer Index Controls）消息，并只使用第一个。
- 请求的索引会被限制到控制器的有效图层范围内。如果两个受控层请求同一个目标索引，则后一个会被跳过并记录一条非致命的 **重复图层索引**（Duplicate Layer Index）消息。
- 受控层会被放置到请求的索引位置。所有未受控层按原始相对顺序填充剩余位置。
- 最后，所有 Layer Index Control 行为都会从各层的状态机中移除并销毁，不会留在构建后的控制器中。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
