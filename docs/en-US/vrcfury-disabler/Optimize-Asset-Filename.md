# Optimize generated asset filenames

**Optimize generated asset filenames** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

When VRCFury saves generated assets, VRCFuryAssetDatabase.MakeFilenameSafe sanitizes each character with repeated string concatenation, reallocating the filename on every character.

## What happens when the switch is enabled

It builds the same sanitized, length-limited, trimmed filename in a single character buffer before returning it.

`Editor/Patches/VRCFuryAssetDatabasePatch.cs` (`VRCFuryAssetDatabasePatch.OptimizeMakeFilenameSafe`) patches `VF.Utils.VRCFuryAssetDatabase.MakeFilenameSafe`. The prefix replaces the original implementation with an optimized equivalent. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster saving when VRCFury writes many generated assets with long names; filenames, truncation, and collision handling are unchanged.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_asset_filename` / `io.github.ykysnk.vrcfury-disabler.optimize_asset_filename` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/VRCFuryAssetDatabasePatch.cs` |
| Patch class | `VRCFuryAssetDatabasePatch.OptimizeMakeFilenameSafe` |
| Patched VRCFury class & method | `VF.Utils.VRCFuryAssetDatabase.MakeFilenameSafe` |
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
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
