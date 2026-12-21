# Disable EditorOnly removal deferral

**Disable EditorOnly removal deferral** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury replaces the VRCSDK's EditorOnly object removal callback with its own deferred pass, keeping EditorOnly objects alive longer during avatar preprocessing.

## What happens when the switch is enabled

The SDK's original removal callback is kept.

`Editor/Patches/KeepEditorOnlyLongerPatch.cs` (`KeepEditorOnlyLongerPatch.SkipKeepEditorOnlyLonger`) patches `VF.Hooks.VrcsdkFixes.KeepEditorOnlyComponentsLongerHook.Init`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

EditorOnly objects may be removed earlier than VRCFury expects, so VRCFury features that reference those temporary objects during preprocessing may fail; normal avatars without such references usually still work.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `keep_editoronly_longer` / `io.github.ykysnk.vrcfury-disabler.keep_editoronly_longer` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/KeepEditorOnlyLongerPatch.cs` |
| Patch class | `KeepEditorOnlyLongerPatch.SkipKeepEditorOnlyLonger` |
| Patched VRCFury class & method | `VF.Hooks.VrcsdkFixes.KeepEditorOnlyComponentsLongerHook.Init` |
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
- [Disable play mode setting changes](./Playmode-Settings.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
