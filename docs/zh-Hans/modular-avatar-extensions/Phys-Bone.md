# MAEX Phys Bone

![MAEX Phys Bone 检视器](/modular-avatar-extensions/phys-bone.png)

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone** 添加。该组件构建为 `VRCPhysBone`。

顶部是 **版本**，提供 VRChat PhysBone 算法版本（默认 `Version_1_1`，较旧的是 `Version_1_0`）。更改它会打开一个警告对话框，说明可能需要调整数值；对话框带有 **打开文档** 和 **继续** 按钮。版本旁边的问号会打开 PhysBone 版本文档。各分区标题也带有 **?** 按钮，用于打开对应的 VRChat PhysBone 文档小节。

## 预览

**预览** 分区无需进入播放模式即可在编辑器中运行 Phys Bone。停止时按钮显示 **开始预览**，运行中显示 **停止预览**；预览运行期间 **应用位置** 可用。每个选中的 Phys Bone 可以一起预览。

- **开始预览** / **停止预览** 启动或停止选中包装器的模拟。
- 运行期间，在场景视图中拖动骨骼即可拉动它；松开时按住 **Shift** 可将骨骼保持在拖动到的姿态。
- **停止预览** 将所有骨骼恢复到原始变换。
- **应用位置** 将骨骼当前的姿态保留为一次可撤销的更改，并停止预览。

脚本重载或播放模式切换时，预览会自动停止。

## 变换

| 字段 | 控制内容 |
| --- | --- |
| **根变换** | 指向链根骨骼的对象引用。 |
| **忽略变换** | 排除在链之外的对象引用可重排序列表。 |
| **忽略其他 Phys Bone** | 忽略虚拟形象上其他 Phys Bone 的根。默认开启。 |
| **端点位置** | 末端骨骼的可选端点偏移。 |
| **多子级类型** | 具有多个子级的分支的处理方式：**Ignore**、**First** 或 **Average**。 |

## 力

**积分类型** 选择 **Simplified** 或 **Advanced**。**拉力**、**弹簧**、**刚度**、**重力**、**重力衰减** 和 **不可移动** 以 `0`–`1` 滑块加输入框显示。**不可移动类型** 选择 **All Motion** 或 **World**。默认力为拉力、弹簧和刚度 `0.2`；重力和不可移动初始为 `0`。

## 限制

**限制类型** 选择 **None**、**Angle**、**Polar** 或 **Hinge**，默认为 **None**。**最大角度 X** 和 **最大角度 Z** 是 `0`–`180` 的滑块，初始为 `45`。**限制旋转** 和 **静态冻结轴** 是 `Vector3` 字段。

## 碰撞

**半径** 是链的碰撞半径（默认 `0`）。**允许碰撞** 是一个 `AdvancedBool`，取值为 **False**、**True** 和 **Other**。嵌套的 **碰撞过滤器** 分区提供 **允许自身**、**允许他人** 和 **内容类型**；当 **允许碰撞** 为 **Other** 时显示，并且其中的两个允许开关只有在 **内容类型** 包含 **Avatar** 时才会额外显示。**内容类型** 提供 **Nothing**、**Avatar**、**World**、**Avatar + World**、**Everything** 和 **Custom**。

**碰撞体** 是对象引用的可重排序列表。构建时，每个引用会解析到该对象上的 `VRCPhysBoneColliderBase`；没有目标或没有碰撞体组件的引用会被跳过并记录日志消息。允许碰撞默认值为 **True**，过滤器允许自身和他人以及所有内容类型。

## 拉伸与挤压

**拉伸运动** 是 `0`–`1` 滑块；**最大拉伸** 是浮点数（默认 `0`）；**最大挤压** 是 `0`–`1` 滑块（默认 `0`）。

## 抓取与摆姿

**允许抓取** 和 **允许摆姿** 是 `AdvancedBool` 字段，默认均为 **True**。每个字段都有一个嵌套过滤分区（**抓取过滤器**、**摆姿过滤器**），在权限为 **Other** 时出现，包含 **允许自身** 和 **允许他人**。**抓取移动** 是从 `0` 到 `1` 的滑块（默认 `0.5`），**吸附到手部** 是开关（默认关闭）。

## 选项

- **参数**：可选的 Phys Bone 参数名（默认为空）。
- **已动画**：仅当受此组件影响的骨骼变换有动画时才启用。开关下方的警告帮助框提醒保持关闭对性能更好。
- **禁用时重置**：禁用时重置 Phys Bone。

## 可动画曲线

每个可动画值旁边都有一个小的 **C** 按钮（在拉力、弹簧、半径和最大角度等数值行上，存在曲线时会变成 **X**）。按下 **C** 会添加默认常量曲线并在下方显示曲线行；按下 **X** 会移除曲线。对于 **限制旋转**，会显示三条标记为 **XYZ** 的曲线。空曲线表示使用普通字段值。

## Gizmos

**显示 Gizmos** 切换场景视图中的绘制。**Gizmo 颜色** 默认为白色，**骨骼不透明度** 和 **限制不透明度** 默认为 `0.5`。Gizmo 会像 VRChat 组件那样绘制链——骨骼线、碰撞胶囊、限制形状以及 Phys Bone 使用的碰撞体——并在链上应用半径和限制曲线。

## 转换为 VRCPhysBone

构建时，该步骤向 GameObject 添加 `VRCPhysBone`，复制匹配的字段（包括 **参数**、曲线、过滤器和 gizmo 设置），将 **根变换** 解析为变换（如果引用解析不到任何内容，则回退到包装器自身的变换），解析 **忽略变换**，并将每个 **碰撞体** 条目解析为 `VRCPhysBoneColliderBase`。如果解析导致某个碰撞体缺失，构建会记录一条非致命消息。如果 GameObject 已有 `VRCPhysBone`，包装器会被跳过并记录一条非致命消息，随后被移除。

## 转换现有的 VRChat 动态组件

你可以将现有的 VRChat 动态组件转换为包装器，而无需等待构建。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 和 `VRCContactReceiver` 上的组件上下文菜单提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 和 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批量项目会转换所选对象下的每个匹配组件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 和 **Convert Contact Receivers To MAEX**。

转换会按名称复制 VRChat 组件的值，将变换引用转换为对象引用，并用包装器替换 VRChat 组件。GameObject 上对应的 Root Transform Path 包装器（如果有）会被移除，因为该包装器直接持有引用。在没有可转换内容、对象已有包装器或对象不在虚拟形象下时，转换会被拒绝并报告；虚拟形象之外的变换、忽略变换或碰撞体引用也会拒绝转换，以免丢失。当同一 GameObject 已有匹配的 MAEX 包装器时，转换会因错误而被拒绝。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
