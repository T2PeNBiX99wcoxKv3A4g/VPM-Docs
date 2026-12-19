# MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** 会在编辑器中以及构建期间将对象放置在虚拟形象的视角位置。它需要 VRChat SDK 基础包（`MAEX_VRCSDK3_BASE`）；未安装该 SDK 时，组件不会存在。

![MAEX View Position 检视器](/modular-avatar-extensions/view-position.png)

当未分配虚拟形象描述符时，检视器顶部会显示一个错误帮助框：*“请为虚拟形象根对象添加虚拟形象描述符。”* 该组件会在编辑器中验证时自行从本对象上方的虚拟形象根对象查找虚拟形象描述符；无需填写描述符字段。其下方是一个 **设置** 分区，包含 **锁定**——一个分轴 X/Y/Z 开关，用于决定哪些世界位置轴跟随视角位置（默认全部开启）。底部信息框显示 *“此对象将跟随视角位置。”*

在编辑器中，`Update` 会在编辑模式下对场景对象运行（不在播放模式下运行）。如果找到虚拟形象描述符，它会计算虚拟形象描述符的 `ViewPosition` 的世界坐标，并将对象的世界位置在 **锁定** 位开启的轴上移动到该点，仅在数值不同时写入变换。

构建步骤是 **Generating** 阶段中的 `ViewPositionPass`，仅对 VRChat Avatar 3.0 构建（`VRChatAvatar30`）启用，并且仅在存在 VRChat SDK 基础包时编译。如果虚拟形象存在任何 View Position 组件但虚拟形象根对象上没有 `VRC_AvatarDescriptor`，则报告 **未找到虚拟形象描述符**（Avatar Descriptor Not Found）错误并停止。否则，它会计算描述符的视角位置，并将每个 View Position 组件的变换的世界位置设为该点。分轴 **锁定** 只影响编辑器预览：构建时会写入完整的世界位置。该组件在 PlatformFinish 时移除。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
