# Disable SDK warning suppression

**Disable SDK warning suppression** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury hides selected VRChat SDK validation messages for avatars using VRCFury, such as too-many-parameters and Write Defaults warnings, so they do not block builds.

## What happens when the switch is enabled

Those SDK warnings/errors are shown normally and can block upload validation.

`Editor/Patches/SuppressSdkWarningsPatch.cs` (`SuppressSdkWarningsPatch.AllowTooManyParameters`) patches `VF.Hooks.VrcsdkFixes.AllowTooManyParametersHook.Prefix`. The prefix replaces the result and skips the original method. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

You will see the original SDK complaints and may have to fix or override them before uploading; useful for diagnosing real parameter or Write Defaults problems.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `suppress_sdk_warnings` / `io.github.ykysnk.vrcfury-disabler.suppress_sdk_warnings` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/SuppressSdkWarningsPatch.cs` |
| Patch class | `SuppressSdkWarningsPatch.AllowTooManyParameters` |
| Patched VRCFury class & method | `VF.Hooks.VrcsdkFixes.AllowTooManyParametersHook.Prefix` |
| Patch type | Prefix result override |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
