# Optimize menu path splitting

**Optimize menu path splitting** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

MenuManager.SplitPath runs Regex.Split and a LINQ Select/ToArray chain every time VRCFury looks up or edits a menu path, allocating regex and iterator overhead for each path.

## What happens when the switch is enabled

A single manual scan splits on unescaped slashes and unescapes escaped slashes with the same empty and trailing segment behavior.

`Editor/Patches/MenuManagerPatch.cs` (`MenuManagerPatch.OptimizeSplitPath`) patches `VF.Utils.MenuManager.SplitPath`. The prefix replaces the original implementation with an optimized equivalent. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster menu creation, moves, and lookups on large menus; resulting paths, escaped slash names, and menu layout are identical.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_menu_path_split` / `io.github.ykysnk.vrcfury-disabler.optimize_menu_path_split` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/MenuManagerPatch.cs` |
| Patch class | `MenuManagerPatch.OptimizeSplitPath` |
| Patched VRCFury class & method | `VF.Utils.MenuManager.SplitPath` |
| Patch type | Prefix fast replacement |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
