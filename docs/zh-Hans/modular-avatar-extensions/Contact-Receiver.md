# MAEX Contact Receiver

![MAEX Contact Receiver 检视器](/modular-avatar-extensions/contact-receiver.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver** 添加。该组件构建为 `VRCContactReceiver`。其检视器包含 **形状**、**过滤**、**接收器** 和 **Gizmos** 分区；各分区以及 **高级参数** 和 **写入材质** 上都有 **?** 帮助按钮，全部会打开 VRChat Contacts 文档。

## 形状

形状字段的行为与发送器相同：**形状类型**（**Sphere**、**Capsule** 或 **Box**）、**半径**（除非 Box 否则显示）、**高度**（仅 Capsule）、**大小**（仅 Box）、**位置** 和 **旋转**。

## 过滤

- **内容类型**：接触组件接受的内容（默认 `Everything`）。
- **允许自身** 和 **允许他人**：仅当 **内容类型** 包含 **Avatar** 时显示；默认均开启。
- **仅本地**：默认关闭。
- **碰撞标签**：可重排序列表，带有与发送器相同的建议标签选择器和自由文本字段。空接收器会显示警告帮助框：“没有碰撞标签的接收器不会产生任何效果。”

## 接收器

**接收器类型** 选择 **Constant**（默认）、**OnEnter** 或 **Proximity**。**参数** 指定由接触组件驱动的参数。参数下方的信息帮助框会随所选类型变化：

- **Constant**：当有发送器位于接收器内部时参数为 `1`，否则为 `0`。
- **OnEnter**：当合成速度高于 **最小速度** 时，参数在单帧内为 `1`；否则为 `0`。
- **Proximity**：参数根据发送器与接收器中心的接近程度在 `0` 到 `1` 之间变化；检测到多个发送器时使用最近的发送器。

**最小速度** 仅在 **OnEnter** 时显示，默认 `0.05`。**使用面邻近度** 仅在 **Box** 时显示，默认关闭；为盒形启用后，邻近提示描述的是与接收器 **+Z** 面的接近程度，而不是与中心的接近程度。**高级参数** 显示 VRChat 高级参数设置。

## 写入材质

**写入材质** 默认关闭。启用后，检视器会显示：

- **目标渲染器**：要写入的渲染器（VRChat 组件将其限制为四个）。
- **写入匹配标签位标志**：切换是否写入匹配标签位标志。
- **着色器参数覆盖**：可选的着色器参数名。
- 一段解释着色器声明的提示，后面跟着声明文本：

```
#include "Packages/com.vrchat.base/ShaderLibrary/VRCContacts.cginc"

VRC_CONTACT_DECLARE(name);
```

`name` 在设置了着色器参数覆盖时使用该覆盖值，否则使用 **参数**，再否则使用 `parameter`。**复制到剪贴板** 会复制该声明。

在接收器分区的底部，信息框指出该参数不需要是 `VRCExpressionParameters` 的同步参数；它已经在本地和远程更新。如果确实使用同步参数，请启用 **仅本地**。

## Gizmos

**显示 Gizmos** 切换绘制（默认开启）。**Gizmo 颜色** 默认为蓝色，即 VRChat 接收器的颜色。

## 转换为 VRCContactReceiver

构建时，该步骤添加 `VRCContactReceiver`，复制匹配字段（包括接收器类型、参数、高级参数和材质写入设置），解析 **根变换**（回退到包装器的变换）并移除包装器。如果 GameObject 已有任何接触组件（`ContactBase`），包装器会被跳过并记录非致命消息，随后被移除。

## 转换现有的 VRChat 动态组件

你可以将现有的 VRChat 动态组件转换为包装器，而无需等待构建。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 和 `VRCContactReceiver` 上的组件上下文菜单提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 和 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批量项目会转换所选对象下的每个匹配组件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 和 **Convert Contact Receivers To MAEX**。

转换会按名称复制 VRChat 组件的值，将变换引用转换为对象引用，并用包装器替换 VRChat 组件。GameObject 上对应的 Root Transform Path 包装器（如果有）会被移除，因为该包装器直接持有引用。在没有可转换内容、对象已有包装器或对象不在虚拟形象下时，转换会被拒绝并报告；虚拟形象之外的变换、忽略变换或碰撞体引用也会拒绝转换，以免丢失。当同一 GameObject 已有匹配的 MAEX 包装器时，转换会因错误而被拒绝。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
