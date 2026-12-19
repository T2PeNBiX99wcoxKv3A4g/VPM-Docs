# MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** 会修正 Modular Avatar 的 MMD 层的顺序，并写入以用户命名的参数，用于报告虚拟形象是否处于 MMD 世界中。它仅在 Modular Avatar 为虚拟形象创建 MMD 层时生效。

![MAEX MMD Layer Fix 检视器](/modular-avatar-extensions/mmd-layer-fix.png)

检视器包含两个分区和一条提示：

- **行为**：一个信息框，内容为 *“构建期间，Modular Avatar MMD Control 层和 Merge Blend Tree 层会被移动到图层索引 2 和 3。缺失的层会用占位层填补，以保持索引稳定。”*
- **MMD 参数**：一个可重新排序的参数条目列表，底部带有添加/移除按钮。每行包含一个名称字段和一个类型字段，可选择 Float、Int 或 Bool。该列表支持该包的右键菜单（移除、复制、上移、下移）。其信息框显示 *“未处于 MMD 世界时每个参数为 1，处于 MMD 世界时为 0。无论其类型设置为何，都会以浮点数添加到 FX 控制器中，因为该状态是以浮点曲线写入的。”*
- 分区下方的提示显示 *“仅当 Modular Avatar 为此虚拟形象创建 MMD 层时生效。”*

构建步骤是 `MmdLayerFixPass`，它在 **Optimizing** 阶段运行，位于 **Modular Avatar 之后**，仅在 VRChat 虚拟形象下编译并启用（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`），并使用 `AnimatorServicesContext`。

该步骤收集虚拟形象中的每个 MMD Layer Fix 组件，包括未激活对象上的组件。如果不存在则直接返回。然后它会读取构建后的 FX 控制器，并在其图层中查找：

- `Modular Avatar: MMD Control`（Modular Avatar 的 MMD 控制层，其动画剪辑用于检测 MMD 世界）。
- `ModularAvatar: Merge Blend Tree`（Modular Avatar 的合并混合树层）。

如果没有 FX 控制器，或者两个层都未找到，则报告一条非致命的 **未找到 MMD 层**（MMD Layers Not Found）错误并返回。否则：

- **参数**：合并虚拟形象中所有 MMD Layer Fix 组件的全部参数条目；忽略空名称，跨组件重复的名称只写入一次。当 MMD Control 层存在时，每个已命名参数都会在 FX 控制器中设为 **Float**，默认值为 0（即使对应行的类型是 Int 或 Bool，即使控制器中已存在该参数），并在 MMD Control 层的检测动画剪辑中添加一条值为 1 的常量浮点曲线。因此，当控制层运行时该参数读数为 1，而在 MMD 世界中 Modular Avatar 的该层被关闭时回退为 0。如果 MMD Control 层没有动画剪辑，则记录非致命的 **未找到 MMD 检测剪辑**（MMD Detection Clip Not Found）错误，并且不写入任何参数。如果列出了参数但缺少 MMD Control 层，则记录非致命的 **未找到 MMD 控制层**（MMD Control Layer Not Found）错误。
- **图层顺序**：当 MMD Control 层当前位于索引 2 之下（索引大于 2）时，将其移动到图层索引 2；当 Merge Blend Tree 层当前位于索引 3 之上时，将其移动到索引 3。如果需要填补空隙才能到达这些索引，该步骤会插入名为 `Modular Avatar EX: MMD Dummy` 的占位层，并带上各自的占位 Bool 参数，以保持固定索引稳定。已经处于正确顺序的层保持原位。

组件本身会在 PlatformFinish 时从构建后的虚拟形象中移除。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
