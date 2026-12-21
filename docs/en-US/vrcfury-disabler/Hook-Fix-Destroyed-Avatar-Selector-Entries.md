# Disable Destroyed avatar selector fix

**Disable Destroyed avatar selector fix** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Ignores destroyed avatar descriptors when formatting the SDK avatar dropdown.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.VrcsdkFixes.FixDestroyedAvatarSelectorEntriesHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

SDK panels may show extra prompts/warnings, lose edits, or hit UI bugs in Play Mode.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_fix_destroyed_avatar_selector_entries` / `io.github.ykysnk.vrcfury-disabler.hook_fix_destroyed_avatar_selector_entries` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixDestroyedAvatarSelectorEntriesHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable SDK control panel in Play Mode](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [Disable SDK builder tab default](./Hook-Default-To-Builder-Tab.md)
- [Disable Hide Unity 2022 recommendation](./Hook-Hide-Unity-2022-Recommendation.md)
- [Disable Hide generated XR settings](./Hook-Hide-XR-Settings.md)
- [Disable Expression parameter inspector fix](./Hook-Fix-Expression-Parameter-Inspector.md)
- [Disable SDK inspector saving fix](./Hook-Fix-Inspector-Saving.md)
- [Disable Layer mask undo fix](./Hook-Fix-Layer-Mask-Undo.md)
- [Disable Test upload thumbnail error fix](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [Disable Contact receiver inspector refresh](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [Disable Remove dead SDK editors](./Hook-Remove-Dead-Editors.md)
- [Disable Skip TMP Essentials prompt](./Hook-Skip-TMP-Essentials-Prompt.md)
- [Disable Suppress blueprint warning](./Hook-Suppress-Blueprint-Warning.md)
- [Disable SDK validator platform fix](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [Disable Unowned avatar clear crash fix](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [Disable Allow missing Animator error fix](./Hook-Allow-Missing-Animator.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
