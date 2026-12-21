# Optimize gizmo selection updates

**Optimize gizmo selection updates** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

On every hierarchy selection change, VRCFuryHideGizmoUnlessSelected.OnSelectionChanged runs for each hide-gizmo component, rebuilds Selection.gameObjects and calls Contains for each one, and rewrites component hide flags even when visibility did not change.

## What happens when the switch is enabled

It uses Selection.Contains, caches the last shown or hidden state per component, and only updates hide flags when that state changes; disabling resets the cache.

`Editor/Patches/VRCFuryHideGizmoUnlessSelectedPatch.cs` (`VRCFuryHideGizmoUnlessSelectedPatch`) patches `VF.Component.VRCFuryHideGizmoUnlessSelected.OnSelectionChanged`, `VF.Component.VRCFuryHideGizmoUnlessSelected.OnDisable`. The prefix replaces the original implementation with an optimized equivalent. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster selection changes in scenes with many VRCFury-generated gizmo-hiding components; gizmo visibility and hierarchy hiding behavior are identical.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_gizmo_selection` / `io.github.ykysnk.vrcfury-disabler.optimize_gizmo_selection` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/VRCFuryHideGizmoUnlessSelectedPatch.cs` |
| Patch class | `VRCFuryHideGizmoUnlessSelectedPatch` |
| Patched VRCFury class & method | `VF.Component.VRCFuryHideGizmoUnlessSelected.OnSelectionChanged`, `VF.Component.VRCFuryHideGizmoUnlessSelected.OnDisable` |
| Patch type | Prefix fast replacement |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
