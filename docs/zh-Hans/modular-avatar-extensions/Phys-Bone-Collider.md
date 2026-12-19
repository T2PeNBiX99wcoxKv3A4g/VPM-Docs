# MAEX Phys Bone Collider

![MAEX Phys Bone Collider 检视器](/modular-avatar-extensions/phys-bone-collider.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider** 添加。该组件构建为 `VRCPhysBoneCollider`。

**根变换** 是检视器顶部的对象引用。其余部分分为三个分区：

## 全局碰撞

**全局碰撞** 使用 `AdvancedBool` 值 **False**、**True** 和 **Other**（默认 **False**）。当全局碰撞为 **Other** 时显示 **内容类型**；当它为 **Other** 且内容类型包含 **Avatar** 时显示 **允许自身** / **允许他人**。将全局碰撞从 **False** 改为其他值会将内容类型设为 **Everything**；设回 **False** 则将其设为 **Nothing**。两个允许开关的默认值均为开启。

## 形状

| 字段 | 控制内容 |
| --- | --- |
| **形状类型** | **Sphere**（默认）、**Capsule** 或 **Plane**。 |
| **半径** | 球体或胶囊的半径（默认 `0.5`）。 |
| **高度** | 胶囊高度（默认 `2`）。 |
| **位置** | 形状的局部位置偏移（默认 `0`）。 |
| **旋转** | 局部旋转偏移，以欧拉角编辑（默认为单位旋转）。 |
| **在边界内** | 使参与碰撞的骨骼保持在形状内部而不是外部。 |
| **骨骼视为球体** | 将参与碰撞的骨骼视为球体而不是胶囊。 |

## Gizmos

**Gizmo 颜色** 默认为绿色，即 VRChat 碰撞体的颜色。碰撞体形状使用解析后的根变换、旋转偏移和最大轴缩放绘制在场景视图中。

## 转换为 VRCPhysBoneCollider

构建时，该步骤添加 `VRCPhysBoneCollider`，复制匹配字段并解析 **根变换**（回退到包装器的变换）。如果 GameObject 已有 `VRCPhysBoneCollider`，包装器会被跳过并记录非致命消息，随后被移除。

## 转换现有的 VRChat 动态组件

你可以将现有的 VRChat 动态组件转换为包装器，而无需等待构建。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 和 `VRCContactReceiver` 上的组件上下文菜单提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 和 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批量项目会转换所选对象下的每个匹配组件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 和 **Convert Contact Receivers To MAEX**。

转换会按名称复制 VRChat 组件的值，将变换引用转换为对象引用，并用包装器替换 VRChat 组件。GameObject 上对应的 Root Transform Path 包装器（如果有）会被移除，因为该包装器直接持有引用。在没有可转换内容、对象已有包装器或对象不在虚拟形象下时，转换会被拒绝并报告；虚拟形象之外的变换、忽略变换或碰撞体引用也会拒绝转换，以免丢失。当同一 GameObject 已有匹配的 MAEX 包装器时，转换会因错误而被拒绝。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
