# Disable Write Defaults repair

**Disable Write Defaults repair** is a switch in the **Avatar Structure** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury scans controllers for mixed Write Defaults settings; if it finds a problem it shows a repair prompt and then applies the chosen Write Defaults strategy to managed layers (or all layers when explicitly configured).

## What happens when the switch is enabled

The automatic scan, prompt, and repair are skipped, and unmanaged layers are never changed automatically; explicit FixWriteDefaults components and MMD compatibility still use their own settings.

`Editor/Patches/FixWriteDefaultsPatch.cs` (`FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy`) patches `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy`. The prefix skips the original VRCFury method only under specific conditions. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Mixed Write Defaults may remain and cause wrong poses, stuck values, or VRChat warnings; enable only if you control Write Defaults yourself.

## When to use it

This card covers the structural fixes VRCFury applies to avatars during a build. Disabling one leaves your authored data in place, so the built avatar can differ from native VRCFury output.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_write_defaults` / `io.github.ykysnk.vrcfury-disabler.fix_write_defaults` |
| UI card | Avatar Structure (`avatar`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixWriteDefaultsPatch.cs` |
| Patch class | `FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy` |
| Patched VRCFury class & method | `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy` |
| Patch type | Conditional prefix skip |

## Related switches

Other switches in the same card:

- [Disable Gesture/FX layer moving](./Gesture-FX-Layer-Move.md)
- [Disable mask and base layer auto-fix](./Mask-Base-Fix.md)
- [Disable automatic object renaming](./Animation-Safe-Rename.md)
- [Disable prefab override reverting](./Prefab-Override-Revert.md)
- [Disable extra avatar removal](./Remove-Extra-Descriptors.md)
- [Disable Animator auto-fix](./Fix-Invalid-Animator.md)
- [Disable default Additive removal](./Remove-Default-Controllers.md)
- [Disable humanoid hips fix](./Fix-Humanoid-Hips.md)
- [Disable invalid layer array fix](./Fix-Invalid-Layers.md)
- [Disable unset playable layer filling](./Fill-Unset-Playable-Layers.md)
- [Disable empty animation cleanup](./Cleanup-Empty-Layers.md)
- [Disable controller parameter fix](./Fix-Bad-Controller-Params.md)
- [Disable duplicate controller renaming](./Unique-Controller-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
