# MAEX Phys Bone Root Transform Path（已弃用）

![MAEX Phys Bone Root Transform Path 检视器](/modular-avatar-extensions/phys-bone-root-transform-path.png)

目标为 `VRCPhysBone`。除 **根变换** 外，它还具有下文所述的 **忽略的变换** 和 **碰撞体** 对象引用列表，各自由自己的开关控制，并应用到所引用 Phys Bone 的 `ignoreTransforms` 和 `colliders`。

## 弃用与迁移

四个 **Root Transform Path** 组件已弃用，因为 MAEX 动态组件包装器现在会自行将每个变换保存为 `AvatarObjectReference`。现有组件在构建时仍然可以工作，但已从 Add Component 菜单中隐藏；其检视器提供按钮以替换为对应的 MAEX 包装器。

| 已弃用的组件 | 替换为 | 引用的 VRChat 组件 |
| --- | --- | --- |
| `ModularAvatarExtensionsPhysBoneRootTransformPath` | **MAEX Phys Bone** | `VRCPhysBone` |
| `ModularAvatarExtensionsPhysBoneColliderRootTransformPath` | **MAEX Phys Bone Collider** | `VRCPhysBoneCollider` |
| `ModularAvatarExtensionsContactSenderRootTransformPath` | **MAEX Contact Sender** | `VRCContactSender` |
| `ModularAvatarExtensionsContactReceiverRootTransformPath` | **MAEX Contact Receiver** | `VRCContactReceiver` |

检视器在旧版 **引用** 分区上方显示 **已弃用的组件** 提示和 **替换为 MAEX ...** 按钮。点击按钮会在一次撤销组中替换每个选中的组件：

- 如果对象上有对应的 VRChat 组件（`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 或 `VRCContactReceiver`），其设置和变换引用会迁移到新的 MAEX 包装器，并移除该 VRChat 组件。
- 如果对象上没有对应的 VRChat 组件，则会在同一 GameObject 上创建一个使用默认值的新 MAEX 包装器。
- 路径组件的 **根变换** 引用会成为包装器的 **根变换**。对于 Phys Bone，如果启用了 **忽略的变换** 或 **碰撞体**，其引用列表会替换包装器的 `ignoreTransforms` 或 `colliders` 列表。
- 移除已弃用的组件。

当目标对象已有对应的 MAEX 包装器、VRChat 组件不在虚拟形象下，或 VRChat 组件因引用位于虚拟形象之外而无法转换时，替换按钮会被禁用。

## 旧版引用与构建行为

所有四个组件都会显示 **引用** 分区，包含一个组件字段（标签为 **Phys Bone**、**Phys Bone Collider**、**Contact Sender** 或 **Contact Receiver**）和 **根变换**（对象引用）。组件字段是必填的；未分配任何内容时会显示“未找到所需组件。”当被引用的组件位于同一 GameObject 上且该处只有一个合适的组件时，组件行会自动隐藏；当包装器的组件字段为空时，它会从同一 GameObject 自动填充自身。

在编辑场景对象时，更改组件或引用会立即更新所引用 VRChat 组件的 `rootTransform`（作为可撤销更改）。清除引用会清除目标的 `rootTransform`。Phys Bone 变体还带有 **忽略的变换** 和 **碰撞体** 列表，各自在列表标题中有一个开关。开关开启时，列表会用解析后的引用替换 `VRCPhysBone` 的 `ignoreTransforms` 或 `colliders`；当开关开启且列表为空时，会清除相应的现有条目。

构建时，**Root Transform Path** 步骤在 **Generating** 阶段运行，位于动态转换步骤之后。对于虚拟形象下的每个路径包装器，它会查找已分配的组件（或同一 GameObject 上目标类型的组件），对于 Avatar Pose System 设置则回退到名为 `APS_PB` 的子对象。它在虚拟形象根对象下解析包装器的路径引用，如果找到的变换与组件的 `rootTransform` 不同，则写入该变换。以下情况会报告错误：

- 找不到目标组件 —— **未找到根变换**（Root Transform Not Found）（“Can't find a {0} component.”；请检查组件路径）；
- 包装器的引用路径无效 —— **无效引用路径**（Invalid Reference Path）（包装器在构建中被跳过；请检查根变换路径）；
- 该路径在虚拟形象根对象下找不到对象 —— **未找到引用路径**（Reference Path Not Found）（“Can't find anything at path '{0}'.”；请检查根变换路径）。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [MAEX Phys Bone](./Phys-Bone.md)
