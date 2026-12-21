# Optimize blendshape name lists

**Optimize blendshape name lists** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

RendererExtensions.GetBlendshapeNames builds an ImmutableHashSet through Enumerable.Range, Select, and ToImmutableHashSet every time a renderer's blend shapes are queried, allocating LINQ iterators and an immutable set.

## What happens when the switch is enabled

It fills a pre-sized HashSet directly from the mesh blend shape indices, returning an empty set when no mesh is assigned.

`Editor/Patches/RendererExtensionsPatch.cs` (`RendererExtensionsPatch.OptimizeGetBlendshapeNames`) patches `VF.Utils.RendererExtensions.GetBlendshapeNames`. The prefix replaces the original implementation with an optimized equivalent. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster blend shape linking, descriptor separation, and face-tracking scans on meshes with many blend shapes; returned names and lookup results are identical.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_blendshape_names` / `io.github.ykysnk.vrcfury-disabler.optimize_blendshape_names` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/RendererExtensionsPatch.cs` |
| Patch class | `RendererExtensionsPatch.OptimizeGetBlendshapeNames` |
| Patched VRCFury class & method | `VF.Utils.RendererExtensions.GetBlendshapeNames` |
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
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
