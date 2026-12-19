# 概览

Modular Avatar Extensions 为 Modular Avatar 虚拟形象工作流添加了额外的组件和一个状态机行为。大多数组件是仅在编辑器中使用的辅助工具，它们会在虚拟形象构建时转换为标准的 VRChat 组件或直接应用，随后从构建后的虚拟形象中移除。

这些组件可通过 **Add Component** 中的 **Modular Avatar EX** 菜单获取。下表按它们影响的对象进行分组。

## 包含内容

| 区域 | 组件 | 页面 |
| --- | --- | --- |
| 变换与层级 | Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control、MMD Layer Fix | [变换与层级](./Transform-and-Hierarchy.md) |
| 响应式对象 | Param-Only Object、Local Only Object、Friends-Only Object、Preview Mode-Only Object、Turn On In Build、Turn Off In Build、Editor Only、Constraint Disabler | [响应式对象](./Reactive-Objects.md) |
| 约束 | Parent Constraint、Position Constraint、Rotation Constraint、Scale Constraint、Aim Constraint、Look At Constraint | [约束](./Constraints.md) |
| 动态 | Phys Bone、Phys Bone Collider、Phys Bone Root Transform Path、Phys Bone Collider Root Transform Path、Contact Sender、Contact Receiver、Contact Sender Root Transform Path、Contact Receiver Root Transform Path | [动态](./Dynamics.md) |
| 虚拟形象与渲染 | Head Chop、Change Material In Build、GPU Instancing、d4rk Avatar Optimizer Exclude | [虚拟形象与渲染](./Avatar-and-Rendering.md) |
| 图标 | Icon Generator、Icon Generator Of Reference、Icon Generator Target、Extra Data - With Shape Key | [图标生成器](./Icons.md) |

## 组件如何工作

- **编辑器辅助工具**：Transform Lock、Transform Follower 以及 Icon Generator 工具等组件在编辑器中工作，不会创建运行时组件。
- **构建时包装器**：约束、Phys Bone、接触组件、Head Chop 以及类 HeadChop 包装器会在 NDMF/Modular Avatar 构建期间转换为 VRChat 组件。
- **构建时更改**：响应式对象组件和构建状态组件（Turn On/Turn Off、New Name、Move To Root、Change Material、GPU Instancing 等）会在虚拟形象构建时修改它。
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
