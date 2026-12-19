# MAEX Head Chop

![MAEX Head Chop 检视器](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** 添加一个替代 VRChat `VRCHeadChop` 的包装器。它具有与 VRChat 组件相同的设置，区别在于每个目标骨骼都保存为 Modular Avatar 的 `AvatarObjectReference`，而不是直接的 `Transform` 引用。这样，在编辑或合并虚拟形象时，目标会持续跟随它指向的对象，并在构建虚拟形象时解析为真正的 `Transform`。

安装 VRChat SDK 基础包（`MAEX_VRCSDK3_BASE`）时该组件可用。

## 检视器

- **目标骨骼**：可重排序列表，带有添加/移除按钮和多行选择。每个条目描述一个要缩放的骨骼：
  - **变换**：指向要缩放骨骼的 `AvatarObjectReference`。构建虚拟形象时，引用相对于包装器解析。
  - **缩放系数**：0 到 1 的滑块及数字字段。`0` 表示骨骼被完全缩放掉；`1` 保持其正常缩放。
  - **应用条件**：选择何时缩放该条目的弹出菜单。选项为 **Always Apply**、**VR Only** 和 **Non-VR Only**（即 `VRCHeadChop.HeadChopBone.ApplyCondition` 的值）。
- **全局缩放系数**：0 到 1 的滑块及数字字段。它应用于每个目标骨骼：`0` 会将所有目标骨骼缩放掉，而 `1` 让每个骨骼自己的系数决定。默认值为 `1`。

检视器还会显示一个信息框：

> 构建虚拟形象时会转换为 VRC Head Chop 组件。变换是引用，因此会跟随它们指向的对象，此组件上的动画也会转移到转换后的组件。

没有缩放的编辑器预览；效果由构建后虚拟形象中转换得到的 `VRCHeadChop` 应用。

## 构建转换

`HeadChopConvertPass` 将虚拟形象中的每个包装器转换为 `VRCHeadChop`：

- 该步骤在 Modular Avatar 插件之后的 NDMF **Transforming** 阶段运行，平台为 VRChat Avatar 3.0。在 Modular Avatar 之后运行可以让对 Modular Avatar 移动或合并过的对象的引用解析到最终进入构建的对象。
- 它会查找虚拟形象层级中的所有 `ModularAvatarExtensionsHeadChop` 组件，包括未激活对象上的组件。
- 对于每个包装器，它在同一 GameObject 上添加 `VRCHeadChop` 并复制：
  - **目标骨骼** 按相同列表位置和顺序复制。每个条目的引用通过包装器解析为 `Transform`；其 **缩放系数** 和 **应用条件** 也会被复制。缺失的条目使用缩放系数 `0` 和 **Always Apply**。
  - **全局缩放系数** 以及组件的启用状态。
- 随后包装器组件会被销毁，因此构建后的虚拟形象中只保留 `VRCHeadChop`。
- 引用无法解析的条目会作为空条目保留在相同索引处，因此按索引指向目标骨骼的动画曲线仍会指向它原本动画的骨骼。当有目标缺失时，构建会报告一条信息消息：**Head Chop 目标缺失**（A head chop target is missing），详情为“`<object name>`：N 个目标没有对象，因此被留空。”
- 转换期间的异常会以包装器作为上下文对象报告并重新抛出。

## 动画重定向

由于包装器在构建时被销毁，绑定到 `ModularAvatarExtensionsHeadChop` 的动画曲线否则会驱动一个已不存在的组件。该步骤通过构建的 animator 服务收集每个包装器所在 GameObject 的所有动画路径（包括对象被移动前的路径），然后重定向这些路径使用的每个剪辑：

| `ModularAvatarExtensionsHeadChop` 上的曲线 | 在 `VRCHeadChop` 上变为 |
| --- | --- |
| `m_Enabled` | `m_Enabled` |
| `globalScaleFactor` | `globalScaleFactor` |
| `targetBones.Array.size` | `targetBones.Array.size` |
| `targetBones.Array.data[i].scaleFactor` | `targetBones.Array.data[i].scaleFactor` |
| `targetBones.Array.data[i].applyCondition` | `targetBones.Array.data[i].applyCondition` |
| `targetBones.Array.data[i].transform` 或 `targetBones.Array.data[i].transform.targetObject` 上的对象引用曲线 | `targetBones.Array.data[i].transform` 上的对象引用曲线，关键帧值从 `GameObject`、`Transform` 或 `Component` 转换为 `Transform` |

对于每条转换后的曲线，曲线会写入同一对象路径处的 `VRCHeadChop` 绑定，并清除原始的包装器绑定。空的对象引用关键帧保持为空。没有对应项的属性上的曲线保持不动。重定向需要构建的 animator 服务；在不提供这些服务的构建中，包装器仍会被转换，但曲线不会被重定向。

## 转换现有的 VRC Head Chops

也可以将现有的 `VRCHeadChop` 组件反向转换为基于引用的包装器：

- `VRCHeadChop` 组件标题上下文菜单中的 **Convert To MAEX Head Chop** 会转换该组件。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** 转换所选对象下所有有效的 `VRCHeadChop`。它会异步处理这些组件，在组件之间让出执行权以保持编辑器响应，并将工作合并为一个撤销组。成功时会向控制台记录 `[Modular Avatar EX] Converted N head chops to MAEX head chops.`。如果有组件被跳过，对话框会列出数量和前十个问题，每个问题也会作为控制台警告记录。如果没有找到有效组件，会显示对话框说明所选对象下没有可转换的 VRC Head Chop 组件。

转换会在同一 GameObject 上添加 `ModularAvatarExtensionsHeadChop`，将每个变换替换为指向该对象的 `AvatarObjectReference`，复制缩放系数、应用条件、**全局缩放系数** 和启用状态，然后销毁旧的 `VRCHeadChop`。它通过 `Undo` 记录在单个折叠组中，因此一次撤销即可恢复之前的组件。

`VRCHeadChop` 仅在满足以下所有条件时才会被转换：

- 它位于虚拟形象下（否则消息为 `'<name>' is not under an avatar.`）。
- 其 GameObject 还没有 `ModularAvatarExtensionsHeadChop`（否则消息为 `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- 每个非空目标变换都是虚拟形象根对象或其子级。虚拟形象之外的目标会中止转换，并显示 `'<name>': The target transform <transform name> is outside the avatar.` 空目标条目会作为空条目保留在相同索引处。

未传入任何组件时会报告“没有可转换的内容。”

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
