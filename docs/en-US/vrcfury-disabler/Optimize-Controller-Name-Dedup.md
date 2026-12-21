# Optimize controller name deduplication

**Optimize controller name deduplication** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

When VRCFury makes layer and state names unique, it calls List.Contains on a growing list for every candidate name, which is O(n²) and slow on controllers with many duplicate names.

## What happens when the switch is enabled

It maintains a hash set incrementally, so each lookup is effectively O(1) while generating exactly the same names.

`Editor/Patches/MakeControllerNamesUniqueServicePatch.cs` (`MakeControllerNamesUniqueServicePatch.OptimizeLayerNameDedup`, `MakeControllerNamesUniqueServicePatch.OptimizeStateNameDedup`) patches `VF.Service.MakeControllerNamesUniqueService.MakeLayerNamesUnique`, `VF.Service.MakeControllerNamesUniqueService.MakeStateNamesUnique`. The transpiler rewrites the method's IL while keeping the same overall step. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster builds on large controllers with many layers/states; output names, suffixes, ordering, and avatar behavior are identical.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_controller_name_dedup` / `io.github.ykysnk.vrcfury-disabler.optimize_controller_name_dedup` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/MakeControllerNamesUniqueServicePatch.cs` |
| Patch class | `MakeControllerNamesUniqueServicePatch.OptimizeLayerNameDedup`, `MakeControllerNamesUniqueServicePatch.OptimizeStateNameDedup` |
| Patched VRCFury class & method | `VF.Service.MakeControllerNamesUniqueService.MakeLayerNamesUnique`, `VF.Service.MakeControllerNamesUniqueService.MakeStateNamesUnique` |
| Patch type | Transpiler |

## Related switches

Other switches in the same card:

- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
