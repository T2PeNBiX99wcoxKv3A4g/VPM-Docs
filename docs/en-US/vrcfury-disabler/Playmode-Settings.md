# Disable play mode setting changes

**Disable play mode setting changes** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury automatically disables domain reload and scene reload when entering Play Mode, making VRCFury play-mode testing start faster.

## What happens when the switch is enabled

Those Play Mode settings are left at your current values.

`Editor/Patches/PlaymodeSettingsPatch.cs` (`PlaymodeSettingsPatch.SkipPlaymodeSettings`) patches `VF.Hooks.UnityFixes.SetPlayModeSettingsHook.Init`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Entering Play Mode may take longer because Unity reloads scripts/scenes normally; your own Play Mode configuration is never overwritten by VRCFury.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `playmode_settings` / `io.github.ykysnk.vrcfury-disabler.playmode_settings` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/PlaymodeSettingsPatch.cs` |
| Patch class | `PlaymodeSettingsPatch.SkipPlaymodeSettings` |
| Patched VRCFury class & method | `VF.Hooks.UnityFixes.SetPlayModeSettingsHook.Init` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
