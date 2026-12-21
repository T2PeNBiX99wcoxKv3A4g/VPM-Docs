# Disable descriptor collider fix

**Disable descriptor collider fix** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury corrects the avatar descriptor's collider transform and mirror flags so original VRChat contacts/colliders are positioned and mirrored correctly after avatar transforms.

## What happens when the switch is enabled

Descriptor collider data is left as authored.

`Editor/Patches/OriginalContactsFixPatch.cs` (`OriginalContactsFixPatch.SkipOriginalContactsFix`) patches `VF.Hooks.OriginalContactsHook.FixInvalidDescriptorColliderInfo`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Original contacts/colliders on avatars with scaling, mirroring, or moved roots may be offset, mirrored incorrectly, or fail validation; if your avatar has no descriptor colliders, there is no effect.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `original_contacts_fix` / `io.github.ykysnk.vrcfury-disabler.original_contacts_fix` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/OriginalContactsFixPatch.cs` |
| Patch class | `OriginalContactsFixPatch.SkipOriginalContactsFix` |
| Patched VRCFury class & method | `VF.Hooks.OriginalContactsHook.FixInvalidDescriptorColliderInfo` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
