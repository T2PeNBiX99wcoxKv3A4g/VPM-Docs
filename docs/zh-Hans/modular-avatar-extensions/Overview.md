# 概览

> **免责声明：** Modular Avatar Extensions（MAEX）是一个从零开始开发的独立非官方包。MAEX 项目与 Modular Avatar（MA）项目完全独立且无关；MAEX 不是 Modular Avatar 的官方包，与 Modular Avatar 项目及其作者没有任何关联或背书关系。


Modular Avatar Extensions 为 Modular Avatar 虚拟形象工作流添加了额外的组件和一个状态机行为。大多数组件是仅在编辑器中使用的辅助工具，它们会在虚拟形象构建时转换为标准的 VRChat 组件或直接应用，随后从构建后的虚拟形象中移除。

这些组件可通过 **Add Component** 中的 **Modular Avatar EX** 菜单获取。每个组件都有自己的页面；下表按它们影响的对象链接到各组件页面。

## 包含内容

| 区域 | 组件 |
| --- | --- |
| 变换与层级 | [Transform Lock](./Transform-Lock.md), [Transform Follower](./Transform-Follower.md), [Move To Root](./Move-To-Root.md), [Move To Root Of Reference](./Move-To-Root-Of-Reference.md), [New Name](./New-Name.md), [View Position](./View-Position.md), [World Scale](./World-Scale.md), [Layer Index Control](./Layer-Index-Control.md), [MMD Layer Fix](./MMD-Layer-Fix.md) |
| 响应式对象 | [Param-Only Object](./Param-Only-Object.md), [Local Only Object](./Local-Only-Object.md), [Friends-Only Object](./Friends-Only-Object.md), [Preview Mode-Only Object](./Preview-Mode-Only-Object.md), [Turn On In Build](./Turn-On-In-Build.md), [Turn Off In Build](./Turn-Off-In-Build.md), [Editor Only](./Editor-Only.md), [Constraint Disabler](./Constraint-Disabler.md)（已弃用） |
| 约束 | [Parent Constraint](./Parent-Constraint.md), [Position Constraint](./Position-Constraint.md), [Rotation Constraint](./Rotation-Constraint.md), [Scale Constraint](./Scale-Constraint.md), [Aim Constraint](./Aim-Constraint.md), [Look At Constraint](./Look-At-Constraint.md) |
| 动态 | [Phys Bone](./Phys-Bone.md), [Phys Bone Collider](./Phys-Bone-Collider.md), [Contact Sender](./Contact-Sender.md), [Contact Receiver](./Contact-Receiver.md), [Phys Bone Root Transform Path](./Phys-Bone-Root-Transform-Path.md)（已弃用）, [Phys Bone Collider Root Transform Path](./Phys-Bone-Collider-Root-Transform-Path.md)（已弃用）, [Contact Sender Root Transform Path](./Contact-Sender-Root-Transform-Path.md)（已弃用）, [Contact Receiver Root Transform Path](./Contact-Receiver-Root-Transform-Path.md)（已弃用） |
| 虚拟形象与渲染 | [Head Chop](./Head-Chop.md), [Change Material In Build](./Change-Material-In-Build.md)（已弃用）, [d4rk Avatar Optimizer Exclude](./D4Rk-Avatar-Optimizer-Exclude.md) |
| 图标 | [Icon Generator](./Icon-Generator.md), [Icon Generator Of Reference](./Icon-Generator-Of-Reference.md), [Icon Generator Target](./Icon-Generator-Target.md), [Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md) |

## 组件如何工作

- **编辑器辅助工具**：Transform Lock、Transform Follower 以及 Icon Generator 工具等组件在编辑器中工作，不会创建运行时组件。
- **构建时包装器**：约束、Phys Bone、接触组件、Head Chop 以及类 HeadChop 包装器会在 NDMF/Modular Avatar 构建期间转换为 VRChat 组件。
- **构建时更改**：响应式对象组件和构建状态组件（Turn On/Turn Off、New Name、Move To Root、Change Material（已弃用）等）会在虚拟形象构建时修改它。
- **清理**：默认情况下，MAEX 组件会从构建后的虚拟形象中移除。如有需要，`AvatarMaexComponent` 上的 `DontDestroyOnBuild` 选项可以保留组件。

该包使用 Modular Avatar 的 NDMF 构建管线（`io.github.ykysnk.ModularAvatarExtensions`）。部分功能还需要 VRChat SDK：仅限虚拟形象的功能由 VRChat Avatars SDK 定义保护，PhysBone/Contact/Head Chop 转换需要 VRChat SDK 基础包。

## 要求

- Unity 2022.3 或更高版本。
- Modular Avatar（`nadena.dev.modular-avatar`），它提供 NDMF。
- VRChat SDK（`com.vrchat.base` 和 `com.vrchat.avatars`），用于虚拟形象功能和 VRChat 组件转换。
- 建议使用 VPM 客户端（例如 ALCOM 或 VPM CLI）进行安装。

## 依赖项

| 包 | 用途 |
| --- | --- |
| `nadena.dev.modular-avatar` | 用于转换和应用 MAEX 组件的 Modular Avatar 与 NDMF 构建管线。 |
| `io.github.ykysnk.utils` | 反射、编辑器辅助工具和共享补丁工具。 |
| `io.github.ykysnk.localization` | 本地化的检视器标签、消息和语言选择器。 |
