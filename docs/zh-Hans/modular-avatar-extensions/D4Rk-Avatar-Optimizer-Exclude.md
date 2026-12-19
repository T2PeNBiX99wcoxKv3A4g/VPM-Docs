# MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude 检视器](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** 会标记其所在对象，使 d4rk Avatar Optimizer 不优化该对象。仅当项目中安装了 d4rk Avatar Optimizer 包（`d4rkpl4y3r.d4rkavataroptimizer`）并定义了 `MAEX_D4RK_AVATAR_OPTIMIZER` 时，该组件、其检视器及其补丁才会被编译。该组件没有设置。

其检视器显示单个信息框：

> 此对象将被排除在 d4rk Avatar Optimizer 之外。

## 排除原理

- 该包通过其 Harmony 补丁加载器 `Loader`（限定名 `io.github.ykysnk.modular-avatar-extensions.patches`，显示名 **Modular Avatar Extensions Patches**）注册一个 Harmony 补丁 `D4RkAvatarOptimizerPatches`。该补丁仅在定义了 `MAEX_D4RK_AVATAR_OPTIMIZER` 时加载。
- 该补丁为 `d4rkAvatarOptimizer.GetAllExcludedTransforms` 添加前缀。如果优化器缓存的排除集合（其 `cache_GetAllExcludedTransforms` 字段）已存在，补丁会返回该缓存。否则，它通过反向补丁调用原始方法，然后查找优化器变换下的每个 `ModularAvatarExtensionsD4RkAvatarOptimizerExclude`（包括未激活对象上的组件），并将每个组件的 `Transform` 及其所有后代添加到排除集合后再返回。
- 由于被标记对象的所有后代也会被添加，将组件放在想要保留的最高对象上，就会排除该对象及其下方的一切。
- 与本页其他组件不同，`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` 重写 `DontDestroyOnBuild` 使其返回 `true`，因此构建末尾的包清理步骤不会移除它。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
