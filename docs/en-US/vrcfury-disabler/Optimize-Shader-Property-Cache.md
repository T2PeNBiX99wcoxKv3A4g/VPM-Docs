# Optimize shader property cache

**Optimize shader property cache** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury clears its entire shader property cache whenever any asset is imported, even a texture, model, or script, so all used shaders must rebuild their property tables (expensive for shaders like Poiyomi with thousands of properties); deleted/moved shaders are not considered.

## What happens when the switch is enabled

The cache is cleared only when imported, moved, or deleted paths are shader-related (.shader, .hlsl, .hlslinc, .cginc, .shadergraph, .shadersubgraph, .compute).

`Editor/Patches/OptimizeShaderPropertyCachePatch.cs` (`OptimizeShaderPropertyCachePatch.OnPostprocessAllAssets`) patches `VF.Utils.ShaderExtensions.ShaderAssetPostprocessor.OnPostprocessAllAssets`. The prefix filters the input and then lets the original method run. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Far fewer cache rebuilds during normal editing and unrelated imports, while shader changes still invalidate the cache correctly; output and shader lookups are unchanged.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_shader_property_cache` / `io.github.ykysnk.vrcfury-disabler.optimize_shader_property_cache` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/OptimizeShaderPropertyCachePatch.cs` |
| Patch class | `OptimizeShaderPropertyCachePatch.OnPostprocessAllAssets` |
| Patched VRCFury class & method | `VF.Utils.ShaderExtensions.ShaderAssetPostprocessor.OnPostprocessAllAssets` |
| Patch type | Prefix input filter |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
