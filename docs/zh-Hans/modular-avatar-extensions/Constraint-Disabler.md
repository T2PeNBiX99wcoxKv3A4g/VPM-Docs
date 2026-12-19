# Constraint Disabler

**MAEX Constraint Disabler** 在编辑时关闭约束，并在构建期间重新开启，因此约束在编辑器中不会移动对象，但在构建后的虚拟形象中仍然生效。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler** 添加。菜单项 **GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** 会为选中的 GameObject 及其子级上找到的每个约束添加一个该组件，跳过已有该组件的对象；当没有任何约束或所有约束都已覆盖时，它会显示一个对话框。

![MAEX Constraint Disabler 检视器](/modular-avatar-extensions/constraint-disabler.png)

在 **设置** 下：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| **约束** | 自动填充 | 要禁用的约束组件。如果为空，在验证组件时会选择同一 GameObject 上的第一个约束。 |
| **启用** | 开启 | 关闭时，该禁用器不执行任何操作，在编辑器中和构建时都保持约束原样。 |

信息框显示：*该约束将在构建前被禁用，并在构建期间重新启用。*

**编辑器行为**

当组件在播放模式之外通过验证或编辑且 **启用** 开启时，它会禁用目标约束：VRChat 约束的 `IsActive` 设为 false，本包的约束包装器的 `isActive` 设为 false，Unity 约束的 `constraintActive` 属性设为 false。这会阻止约束在虚拟形象组装期间求解并写入变换。该字段接受 **约束** 组件；当指定的组件不受支持时，会显示验证错误 **目标组件不是约束组件**（The target component is not a constraint component）；当有效约束位于同一 GameObject 上且是那里唯一的约束时，该字段会被隐藏。

**构建行为**

`ConstraintDisablerPass` 在 **Generating** 阶段运行，仅适用于 VRChat 虚拟形象，位于约束包装器被转换之前。

- **启用** 关闭的禁用器会被跳过。
- 目标缺失时报告错误 **未找到约束**（Constraint Not Found）（*无法找到约束组件。*）。
- VRChat 约束通过 `IsActive = true` 启用，本包的约束包装器通过 `isActive = true` 启用，Unity 约束通过其激活属性设置 `constraintActive = true` 启用。
- 任何其他组件类型都会报告 **未知约束类型**（Unknown Constraint Type）（*目标组件不是约束组件。*）。

由于该步骤在转换步骤之前运行，在此处恢复的包装器会在构建后的虚拟形象中成为启用的约束。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
