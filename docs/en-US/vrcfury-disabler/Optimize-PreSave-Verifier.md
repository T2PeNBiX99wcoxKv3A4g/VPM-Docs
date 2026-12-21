# Optimize pre-save verification

**Optimize pre-save verification** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Whenever assets are saved, VRCFury checks every saved path for broken VRCFury components, opening scenes/prefabs and calling LoadAllAssetsAtPath even on generated controllers, clips, and other temporary build outputs under Packages/com.vrcfury.temp.

## What happens when the switch is enabled

Paths under Packages/com.vrcfury.temp/ are skipped during this pre-save scan, while every user scene, prefab, and asset is still checked normally.

`Editor/Patches/OptimizePreSaveVerifierPatch.cs` (`OptimizePreSaveVerifierPatch.OnWillSaveAssets`) patches `VF.PreSaveVerifier.OnWillSaveAssets`. The prefix filters the input and then lets the original method run. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Faster asset saves and build flushes on large generated assets; broken user components are still blocked from saving, and temporary generated assets are not user-editable VRCFury components anyway.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_presave_verifier` / `io.github.ykysnk.vrcfury-disabler.optimize_presave_verifier` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/OptimizePreSaveVerifierPatch.cs` |
| Patch class | `OptimizePreSaveVerifierPatch.OnWillSaveAssets` |
| Patched VRCFury class & method | `VF.PreSaveVerifier.OnWillSaveAssets` |
| Patch type | Prefix input filter |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
