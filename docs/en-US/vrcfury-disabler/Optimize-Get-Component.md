# Optimize type component lookups

**Optimize type component lookups** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VFGameObject.GetComponent(Type) calls GetComponents(type) and filters the whole array to handle null or corrupt components, allocating a temporary component array on every lookup; this runs often during validation, binding checks, and play-mode scanning.

## What happens when the switch is enabled

It asks Unity for GameObject.GetComponent(type) directly, falling back to the original filtered array path only if the result is suspicious or invalid.

`Editor/Patches/OptimizeGetComponentPatch.cs` (`OptimizeGetComponentPatch.GetComponent`) patches `VF.Utils.VFGameObject.GetComponent(Type)`. The prefix replaces the original implementation with an optimized equivalent. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Fewer temporary arrays and less GC pressure during builds, inspectors, and play-mode startup; returned components are the same, and generic GetComponent&lt;T&gt; behavior is unchanged.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_get_component` / `io.github.ykysnk.vrcfury-disabler.optimize_get_component` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/OptimizeGetComponentPatch.cs` |
| Patch class | `OptimizeGetComponentPatch.GetComponent` |
| Patched VRCFury class & method | `VF.Utils.VFGameObject.GetComponent(Type)` |
| Patch type | Prefix fast replacement |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
