# Disable parameter compressor

**Disable parameter compressor** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury compresses expression parameters into generated sync layers, saves desktop parameter alignment data, and aligns mobile parameters so avatars with many toggles fit VRChat's 256-bit sync limit.

## What happens when the switch is enabled

Compression and desktop/mobile alignment are skipped, while debug copies and build reports still run.

`Editor/Patches/ParameterCompressorPatch.cs` (`ParameterCompressorPatch.SkipParameterCompressor`) patches `VF.Service.Compressor.ParameterCompressorService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Avatars with many synced parameters may exceed the limit and fail upload, or desktop and mobile may not match; use only if you manage expression parameters yourself.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `parameter_compressor` / `io.github.ykysnk.vrcfury-disabler.parameter_compressor` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/ParameterCompressorPatch.cs` |
| Patch class | `ParameterCompressorPatch.SkipParameterCompressor` |
| Patched VRCFury class & method | `VF.Service.Compressor.ParameterCompressorService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
