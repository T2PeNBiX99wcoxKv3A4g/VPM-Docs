# MAEX Contact Sender

![MAEX Contact Sender 检视器](/modular-avatar-extensions/contact-sender.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender** 添加。该组件构建为 `VRCContactSender`。检视器包含 **形状**、**过滤** 和 **Gizmos** 分区，其中形状和过滤带有 **?** 帮助按钮，用于打开 VRChat Contacts 文档。

## 形状

| 字段 | 可见性与含义 |
| --- | --- |
| **形状类型** | **Sphere**（默认）、**Capsule** 或 **Box**。 |
| **半径** | 除非形状为 **Box**，否则显示；默认 `0.5`。 |
| **高度** | 仅在 **Capsule** 时显示；默认 `2`。 |
| **大小** | 仅在 **Box** 时显示；默认 `(1, 1, 1)`。 |
| **位置** | 局部位置偏移（默认 `0`）。 |
| **旋转** | 局部旋转偏移，以欧拉角编辑（默认为单位旋转）。 |

## 过滤

- **内容类型**：接触组件交互的内容（默认 `Everything`）。
- **仅本地**：接触组件是否仅在本地生效（默认关闭）。
- **碰撞标签**：可重排序的字符串列表。每一行都有一个标签选择器，列出 VRChat 建议的标签，并带有用于标签的自由文本字段；不匹配任何建议的标签会显示 **Custom**。默认列表为空。

Contact Sender 没有 **允许自身** 或 **允许他人** 字段；那些是接收器的权限。

## Gizmos

**显示 Gizmos** 切换场景视图中的绘制（默认开启）。**Gizmo 颜色** 默认为黄色，即 VRChat 发送器的颜色。形状在根变换的空间中绘制。

## 转换为 VRCContactSender

构建时，该步骤添加 `VRCContactSender`，复制匹配字段，解析 **根变换**（回退到包装器的变换）并移除包装器。如果 GameObject 已有任何接触组件（`ContactBase`），包装器会被跳过并记录非致命消息，随后被移除。

## 转换现有的 VRChat 动态组件

你可以将现有的 VRChat 动态组件转换为包装器，而无需等待构建。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 和 `VRCContactReceiver` 上的组件上下文菜单提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 和 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批量项目会转换所选对象下的每个匹配组件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 和 **Convert Contact Receivers To MAEX**。

转换会按名称复制 VRChat 组件的值，将变换引用转换为对象引用，并用包装器替换 VRChat 组件。GameObject 上对应的 Root Transform Path 包装器（如果有）会被移除，因为该包装器直接持有引用。在没有可转换内容、对象已有包装器或对象不在虚拟形象下时，转换会被拒绝并报告；虚拟形象之外的变换、忽略变换或碰撞体引用也会拒绝转换，以免丢失。当同一 GameObject 已有匹配的 MAEX 包装器时，转换会因错误而被拒绝。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
