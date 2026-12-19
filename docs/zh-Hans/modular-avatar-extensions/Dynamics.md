# 动态

动态组件是 VRChat PhysBone 和 Contact 在编辑器阶段的包装器。向虚拟形象添加包装器，在检视器中配置它，NDMF 构建就会在同一个 GameObject 上将之转换为匹配的 VRChat 组件。包装器将每个变换保存为 `AvatarObjectReference`，因此在你移动或编辑虚拟形象时，引用会跟随它们指向的对象。包装器本身会从构建后的虚拟形象中移除。

Phys Bone 和 Contact 包装器仅在安装了 VRChat SDK 基础包（`com.vrchat.base`，定义 `MAEX_VRCSDK3_BASE`）时才会被编译和转换，转换步骤适用于 VRChat Avatar 3.0 构建。转换在 Modular Avatar 之前的 NDMF **Generating** 阶段运行，碰撞体会在 Phys Bone 之前转换，以便 Phys Bone 能解析其碰撞体列表。组件值和默认值与对应的 VRChat 组件一致，因此构建时按名称将它们复制过去。

四个 **Root Transform Path** 组件已弃用。现有组件在构建时仍然可以工作，但已从 Add Component 菜单中隐藏；其检视器提供按钮以替换为对应的 MAEX 动态组件包装器。

## MAEX Phys Bone

![MAEX Phys Bone 检视器](/modular-avatar-extensions/phys-bone.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone** 添加。该组件构建为 `VRCPhysBone`。

顶部是 **版本**，提供 VRChat PhysBone 算法版本（默认 `Version_1_1`，较旧的是 `Version_1_0`）。更改它会打开一个警告对话框，说明可能需要调整数值；对话框带有 **打开文档** 和 **继续** 按钮。版本旁边的问号会打开 PhysBone 版本文档。各分区标题也带有 **?** 按钮，用于打开对应的 VRChat PhysBone 文档小节。

### 预览

**预览** 分区无需进入播放模式即可在编辑器中运行 Phys Bone。停止时按钮显示 **开始预览**，运行中显示 **停止预览**；预览运行期间 **应用位置** 可用。每个选中的 Phys Bone 可以一起预览。

- **开始预览** / **停止预览** 启动或停止选中包装器的模拟。
- 运行期间，在场景视图中拖动骨骼即可拉动它；松开时按住 **Shift** 可将骨骼保持在拖动到的姿态。
- **停止预览** 将所有骨骼恢复到原始变换。
- **应用位置** 将骨骼当前的姿态保留为一次可撤销的更改，并停止预览。

脚本重载或播放模式切换时，预览会自动停止。

### 变换

| 字段 | 控制内容 |
| --- | --- |
| **根变换** | 指向链根骨骼的对象引用。 |
| **忽略变换** | 排除在链之外的对象引用可重排序列表。 |
| **忽略其他 Phys Bone** | 忽略虚拟形象上其他 Phys Bone 的根。默认开启。 |
| **端点位置** | 末端骨骼的可选端点偏移。 |
| **多子级类型** | 具有多个子级的分支的处理方式：**Ignore**、**First** 或 **Average**。 |

### 力

**积分类型** 选择 **Simplified** 或 **Advanced**。**拉力**、**弹簧**、**刚度**、**重力**、**重力衰减** 和 **不可移动** 以 `0`–`1` 滑块加输入框显示。**不可移动类型** 选择 **All Motion** 或 **World**。默认力为拉力、弹簧和刚度 `0.2`；重力和不可移动初始为 `0`。

### 限制

**限制类型** 选择 **None**、**Angle**、**Polar** 或 **Hinge**，默认为 **None**。**最大角度 X** 和 **最大角度 Z** 是 `0`–`180` 的滑块，初始为 `45`。**限制旋转** 和 **静态冻结轴** 是 `Vector3` 字段。

### 碰撞

**半径** 是链的碰撞半径（默认 `0`）。**允许碰撞** 是一个 `AdvancedBool`，取值为 **False**、**True** 和 **Other**。嵌套的 **碰撞过滤器** 分区提供 **允许自身**、**允许他人** 和 **内容类型**；当 **允许碰撞** 为 **Other** 时显示，并且其中的两个允许开关只有在 **内容类型** 包含 **Avatar** 时才会额外显示。**内容类型** 提供 **Nothing**、**Avatar**、**World**、**Avatar + World**、**Everything** 和 **Custom**。

**碰撞体** 是对象引用的可重排序列表。构建时，每个引用会解析到该对象上的 `VRCPhysBoneColliderBase`；没有目标或没有碰撞体组件的引用会被跳过并记录日志消息。允许碰撞默认值为 **True**，过滤器允许自身和他人以及所有内容类型。

### 拉伸与挤压

**拉伸运动** 是 `0`–`1` 滑块；**最大拉伸** 是浮点数（默认 `0`）；**最大挤压** 是 `0`–`1` 滑块（默认 `0`）。

### 抓取与摆姿

**允许抓取** 和 **允许摆姿** 是 `AdvancedBool` 字段，默认均为 **True**。每个字段都有一个嵌套过滤分区（**抓取过滤器**、**摆姿过滤器**），在权限为 **Other** 时出现，包含 **允许自身** 和 **允许他人**。**抓取移动** 是从 `0` 到 `1` 的滑块（默认 `0.5`），**吸附到手部** 是开关（默认关闭）。

### 选项

- **参数**：可选的 Phys Bone 参数名（默认为空）。
- **已动画**：仅当受此组件影响的骨骼变换有动画时才启用。开关下方的警告帮助框提醒保持关闭对性能更好。
- **禁用时重置**：禁用时重置 Phys Bone。

### 可动画曲线

每个可动画值旁边都有一个小的 **C** 按钮（在拉力、弹簧、半径和最大角度等数值行上，存在曲线时会变成 **X**）。按下 **C** 会添加默认常量曲线并在下方显示曲线行；按下 **X** 会移除曲线。对于 **限制旋转**，会显示三条标记为 **XYZ** 的曲线。空曲线表示使用普通字段值。

### Gizmos

**显示 Gizmos** 切换场景视图中的绘制。**Gizmo 颜色** 默认为白色，**骨骼不透明度** 和 **限制不透明度** 默认为 `0.5`。Gizmo 会像 VRChat 组件那样绘制链——骨骼线、碰撞胶囊、限制形状以及 Phys Bone 使用的碰撞体——并在链上应用半径和限制曲线。

### 转换为 VRCPhysBone

构建时，该步骤向 GameObject 添加 `VRCPhysBone`，复制匹配的字段（包括 **参数**、曲线、过滤器和 gizmo 设置），将 **根变换** 解析为变换（如果引用解析不到任何内容，则回退到包装器自身的变换），解析 **忽略变换**，并将每个 **碰撞体** 条目解析为 `VRCPhysBoneColliderBase`。如果解析导致某个碰撞体缺失，构建会记录一条非致命消息。如果 GameObject 已有 `VRCPhysBone`，包装器会被跳过并记录一条非致命消息，随后被移除。

## MAEX Phys Bone Collider

![MAEX Phys Bone Collider 检视器](/modular-avatar-extensions/phys-bone-collider.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider** 添加。该组件构建为 `VRCPhysBoneCollider`。

**根变换** 是检视器顶部的对象引用。其余部分分为三个分区：

### 全局碰撞

**全局碰撞** 使用 `AdvancedBool` 值 **False**、**True** 和 **Other**（默认 **False**）。当全局碰撞为 **Other** 时显示 **内容类型**；当它为 **Other** 且内容类型包含 **Avatar** 时显示 **允许自身** / **允许他人**。将全局碰撞从 **False** 改为其他值会将内容类型设为 **Everything**；设回 **False** 则将其设为 **Nothing**。两个允许开关的默认值均为开启。

### 形状

| 字段 | 控制内容 |
| --- | --- |
| **形状类型** | **Sphere**（默认）、**Capsule** 或 **Plane**。 |
| **半径** | 球体或胶囊的半径（默认 `0.5`）。 |
| **高度** | 胶囊高度（默认 `2`）。 |
| **位置** | 形状的局部位置偏移（默认 `0`）。 |
| **旋转** | 局部旋转偏移，以欧拉角编辑（默认为单位旋转）。 |
| **在边界内** | 使参与碰撞的骨骼保持在形状内部而不是外部。 |
| **骨骼视为球体** | 将参与碰撞的骨骼视为球体而不是胶囊。 |

### Gizmos

**Gizmo 颜色** 默认为绿色，即 VRChat 碰撞体的颜色。碰撞体形状使用解析后的根变换、旋转偏移和最大轴缩放绘制在场景视图中。

### 转换为 VRCPhysBoneCollider

构建时，该步骤添加 `VRCPhysBoneCollider`，复制匹配字段并解析 **根变换**（回退到包装器的变换）。如果 GameObject 已有 `VRCPhysBoneCollider`，包装器会被跳过并记录非致命消息，随后被移除。

## Root Transform Path 组件（已弃用）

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

所有四个组件都会显示 **引用** 分区，包含一个组件字段（标签为 **Phys Bone**、**Phys Bone Collider**、**Contact Sender** 或 **Contact Receiver**）和 **根变换**（对象引用）。组件字段是必填的；未分配任何内容时会显示“未找到所需组件。”当被引用的组件位于同一 GameObject 上且该处只有一个合适的组件时，组件行会自动隐藏；当包装器的组件字段为空时，它会从同一 GameObject 自动填充自身。

在编辑场景对象时，更改组件或引用会立即更新所引用 VRChat 组件的 `rootTransform`（作为可撤销更改）。清除引用会清除目标的 `rootTransform`。Phys Bone 变体还带有 **忽略的变换** 和 **碰撞体** 列表，各自在列表标题中有一个开关。开关开启时，列表会用解析后的引用替换 `VRCPhysBone` 的 `ignoreTransforms` 或 `colliders`；当开关开启且列表为空时，会清除相应的现有条目。

构建时，**Root Transform Path** 步骤在 **Generating** 阶段运行，位于动态转换步骤之后。对于虚拟形象下的每个路径包装器，它会查找已分配的组件（或同一 GameObject 上目标类型的组件），对于 Avatar Pose System 设置则回退到名为 `APS_PB` 的子对象。它在虚拟形象根对象下解析包装器的路径引用，如果找到的变换与组件的 `rootTransform` 不同，则写入该变换。以下情况会报告错误：

- 找不到目标组件 —— **未找到根变换**（Root Transform Not Found）（“Can't find a {0} component.”；请检查组件路径）；
- 包装器的引用路径无效 —— **无效引用路径**（Invalid Reference Path）（包装器在构建中被跳过；请检查根变换路径）；
- 该路径在虚拟形象根对象下找不到对象 —— **未找到引用路径**（Reference Path Not Found）（“Can't find anything at path '{0}'.”；请检查根变换路径）。

### MAEX Phys Bone Root Transform Path

![MAEX Phys Bone Root Transform Path 检视器](/modular-avatar-extensions/phys-bone-root-transform-path.png)

目标为 `VRCPhysBone`。除 **根变换** 外，它还具有上文所述的 **忽略的变换** 和 **碰撞体** 对象引用列表，各自由自己的开关控制，并应用到所引用 Phys Bone 的 `ignoreTransforms` 和 `colliders`。

### MAEX Phys Bone Collider Root Transform Path

![MAEX Phys Bone Collider Root Transform Path 检视器](/modular-avatar-extensions/phys-bone-collider-root-transform-path.png)

目标为 `VRCPhysBoneCollider`，仅包含共用的 **引用** 分区：组件字段和 **根变换**。

### MAEX Contact Sender Root Transform Path

![MAEX Contact Sender Root Transform Path 检视器](/modular-avatar-extensions/contact-sender-root-transform-path.png)

目标为 `VRCContactSender`，仅包含共用的 **引用** 分区。

### MAEX Contact Receiver Root Transform Path

![MAEX Contact Receiver Root Transform Path 检视器](/modular-avatar-extensions/contact-receiver-root-transform-path.png)

目标为 `VRCContactReceiver`，仅包含共用的 **引用** 分区。

## MAEX Contact Sender

![MAEX Contact Sender 检视器](/modular-avatar-extensions/contact-sender.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender** 添加。该组件构建为 `VRCContactSender`。检视器包含 **形状**、**过滤** 和 **Gizmos** 分区，其中形状和过滤带有 **?** 帮助按钮，用于打开 VRChat Contacts 文档。

### 形状

| 字段 | 可见性与含义 |
| --- | --- |
| **形状类型** | **Sphere**（默认）、**Capsule** 或 **Box**。 |
| **半径** | 除非形状为 **Box**，否则显示；默认 `0.5`。 |
| **高度** | 仅在 **Capsule** 时显示；默认 `2`。 |
| **大小** | 仅在 **Box** 时显示；默认 `(1, 1, 1)`。 |
| **位置** | 局部位置偏移（默认 `0`）。 |
| **旋转** | 局部旋转偏移，以欧拉角编辑（默认为单位旋转）。 |

### 过滤

- **内容类型**：接触组件交互的内容（默认 `Everything`）。
- **仅本地**：接触组件是否仅在本地生效（默认关闭）。
- **碰撞标签**：可重排序的字符串列表。每一行都有一个标签选择器，列出 VRChat 建议的标签，并带有用于标签的自由文本字段；不匹配任何建议的标签会显示 **Custom**。默认列表为空。

Contact Sender 没有 **允许自身** 或 **允许他人** 字段；那些是接收器的权限。

### Gizmos

**显示 Gizmos** 切换场景视图中的绘制（默认开启）。**Gizmo 颜色** 默认为黄色，即 VRChat 发送器的颜色。形状在根变换的空间中绘制。

### 转换为 VRCContactSender

构建时，该步骤添加 `VRCContactSender`，复制匹配字段，解析 **根变换**（回退到包装器的变换）并移除包装器。如果 GameObject 已有任何接触组件（`ContactBase`），包装器会被跳过并记录非致命消息，随后被移除。

## MAEX Contact Receiver

![MAEX Contact Receiver 检视器](/modular-avatar-extensions/contact-receiver.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver** 添加。该组件构建为 `VRCContactReceiver`。其检视器包含 **形状**、**过滤**、**接收器** 和 **Gizmos** 分区；各分区以及 **高级参数** 和 **写入材质** 上都有 **?** 帮助按钮，全部会打开 VRChat Contacts 文档。

### 形状

形状字段的行为与发送器相同：**形状类型**（**Sphere**、**Capsule** 或 **Box**）、**半径**（除非 Box 否则显示）、**高度**（仅 Capsule）、**大小**（仅 Box）、**位置** 和 **旋转**。

### 过滤

- **内容类型**：接触组件接受的内容（默认 `Everything`）。
- **允许自身** 和 **允许他人**：仅当 **内容类型** 包含 **Avatar** 时显示；默认均开启。
- **仅本地**：默认关闭。
- **碰撞标签**：可重排序列表，带有与发送器相同的建议标签选择器和自由文本字段。空接收器会显示警告帮助框：“没有碰撞标签的接收器不会产生任何效果。”

### 接收器

**接收器类型** 选择 **Constant**（默认）、**OnEnter** 或 **Proximity**。**参数** 指定由接触组件驱动的参数。参数下方的信息帮助框会随所选类型变化：

- **Constant**：当有发送器位于接收器内部时参数为 `1`，否则为 `0`。
- **OnEnter**：当合成速度高于 **最小速度** 时，参数在单帧内为 `1`；否则为 `0`。
- **Proximity**：参数根据发送器与接收器中心的接近程度在 `0` 到 `1` 之间变化；检测到多个发送器时使用最近的发送器。

**最小速度** 仅在 **OnEnter** 时显示，默认 `0.05`。**使用面邻近度** 仅在 **Box** 时显示，默认关闭；为盒形启用后，邻近提示描述的是与接收器 **+Z** 面的接近程度，而不是与中心的接近程度。**高级参数** 显示 VRChat 高级参数设置。

### 写入材质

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

### Gizmos

**显示 Gizmos** 切换绘制（默认开启）。**Gizmo 颜色** 默认为蓝色，即 VRChat 接收器的颜色。

### 转换为 VRCContactReceiver

构建时，该步骤添加 `VRCContactReceiver`，复制匹配字段（包括接收器类型、参数、高级参数和材质写入设置），解析 **根变换**（回退到包装器的变换）并移除包装器。如果 GameObject 已有任何接触组件（`ContactBase`），包装器会被跳过并记录非致命消息，随后被移除。

## 转换现有的 VRChat 动态组件

你可以将现有的 VRChat 动态组件转换为包装器，而无需等待构建。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 和 `VRCContactReceiver` 上的组件上下文菜单提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 和 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批量项目会转换所选对象下的每个匹配组件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 和 **Convert Contact Receivers To MAEX**。

转换会按名称复制 VRChat 组件的值，将变换引用转换为对象引用，并用包装器替换 VRChat 组件。GameObject 上对应的 Root Transform Path 包装器（如果有）会被移除，因为该包装器直接持有引用。在没有可转换内容、对象已有包装器或对象不在虚拟形象下时，转换会被拒绝并报告；虚拟形象之外的变换、忽略变换或碰撞体引用也会拒绝转换，以免丢失。当同一 GameObject 已有匹配的 MAEX 包装器时，转换会因错误而被拒绝。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束](./Constraints.md)
