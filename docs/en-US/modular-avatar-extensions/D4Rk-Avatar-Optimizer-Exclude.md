# MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude inspector](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** marks the object it is on so d4rk Avatar Optimizer does not optimize it. The component, its Inspector, and its patch are compiled only when the d4rk Avatar Optimizer package (`d4rkpl4y3r.d4rkavataroptimizer`) is installed in the project, which defines `MAEX_D4RK_AVATAR_OPTIMIZER`. The component has no settings.

Its Inspector shows a single info box:

> This object will be excluded from d4rk Avatar Optimizer.

## How the exclusion works

- The package registers a Harmony patch, `D4RkAvatarOptimizerPatches`, through its Harmony patch loader `Loader` (qualified name `io.github.ykysnk.modular-avatar-extensions.patches`, display name **Modular Avatar Extensions Patches**). The patch is loaded only when `MAEX_D4RK_AVATAR_OPTIMIZER` is defined.
- The patch prefixes `d4rkAvatarOptimizer.GetAllExcludedTransforms`. If the optimizer's cached exclusion set (its `cache_GetAllExcludedTransforms` field) already exists, the patch returns that cache. Otherwise it calls the original method through a reverse patch, then finds every `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` under the optimizer's transform, including on inactive objects, and adds each component's `Transform` and all of its descendants to the exclusion set before returning it.
- Because every descendant of the marked object is added as well, placing the component on the highest object you want kept excludes that object and everything below it.
- Unlike most other MAEX components, `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` overrides `DontDestroyOnBuild` to return `true`, so the package's clean-up step at the end of the build does not remove it.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
