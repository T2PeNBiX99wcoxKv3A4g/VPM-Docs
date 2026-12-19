# 安装

该包为 `io.github.ykysnk.modular-avatar-extensions`，通过仓库 [https://t2penbix99wcoxkv3a4g.github.io/VPM/](https://t2penbix99wcoxkv3a4g.github.io/VPM/) 分发。

将仓库添加到 ALCOM 或 VPM CLI，然后安装 **Modular Avatar Extensions**。它的 VPM 依赖项——Modular Avatar、`io.github.ykysnk.utils` 和 `io.github.ykysnk.localization`——会自动安装。需要 Unity 2022.3 或更高版本。

虚拟形象功能使用 VRChat SDK；还需在项目中安装 `com.vrchat.base` 和 `com.vrchat.avatars`（VRChat Creator Companion 或 ALCOM 会为 VRChat 虚拟形象项目自动添加它们）。

## 安装之后

组件会出现在 **Add Component &gt; Modular Avatar EX** 下。菜单中的分类包括 **Constraint** 和 **Reference Extra Datas**；其余组件直接位于 **Modular Avatar EX** 下。完整列表请参见 [概览](./Overview.md)，各个组件的说明请参见 [图标生成器](./Icons.md) 或 [变换与层级](./Transform-and-Hierarchy.md)。

- 将组件添加到虚拟形象对象上，并在检视器中进行配置。大多数组件在应用其效果后会从构建后的虚拟形象中移除；至于是编辑器辅助工具、构建时包装器还是构建时更改，请参见各个页面。
- **Layer Index Control** 是一个状态机行为。请从 Animator 的行为菜单将其添加到 Animator 层的状态机上。
- 构建更改由 Modular Avatar 的 NDMF 构建管线应用。像往常一样通过 Modular Avatar / NDMF 构建虚拟形象，即可查看转换后的结果。

## 更新

像往常一样从 VPM 客户端更新该包。组件及其检视器布局会跟随 VPM 选择的版本；该包不会创建任何项目资源。
