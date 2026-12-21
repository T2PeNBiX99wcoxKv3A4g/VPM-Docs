# Disable temp build cleanup

**Disable temp build cleanup** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Before uploads and play mode, VRCFury cleans old temporary build outputs and stale SPS shader caches under Packages/com.vrcfury.temp while keeping folders still used by open avatars.

## What happens when the switch is enabled

That cleanup is skipped, but debug copies and build reports still run.

`Editor/Patches/AvatarPreprocessCleanupPatch.cs` (`AvatarPreprocessCleanupPatch.SkipAvatarPreprocessCleanup`) patches `VF.Service.CleanTmpDirService.Cleanup`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Temporary build files and shader caches keep accumulating on disk and old outputs can bloat the project, though the built avatar itself is unchanged.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `avatar_preprocess_cleanup` / `io.github.ykysnk.vrcfury-disabler.avatar_preprocess_cleanup` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/AvatarPreprocessCleanupPatch.cs` |
| Patch class | `AvatarPreprocessCleanupPatch.SkipAvatarPreprocessCleanup` |
| Patched VRCFury class & method | `VF.Service.CleanTmpDirService.Cleanup` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
