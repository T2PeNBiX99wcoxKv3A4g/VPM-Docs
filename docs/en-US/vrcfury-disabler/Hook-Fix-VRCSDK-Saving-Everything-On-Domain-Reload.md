# Disable Stop SDK SaveAssets on domain reload

**Disable Stop SDK SaveAssets on domain reload** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Removes the SDK's SaveAssets call from domain reload audio setup.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

VRCFury avatars may hit the original SDK avatar bug this patch fixes.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_fix_vrcsdk_saving_everything_on_domain_reload` / `io.github.ykysnk.vrcfury-disabler.hook_fix_vrcsdk_saving_everything_on_domain_reload` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [Disable Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [Disable Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [Disable Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [Disable Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [Disable Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [Disable Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [Disable Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [Disable Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [Disable Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [Disable Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [Disable Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [Disable Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [Disable XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [Disable Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [Disable SDK validation whitelist](./Hook-Whitelist-Patch.md)
- [Disable Parallel import settings fix](./Hook-Fix-Parallel-Import-Settings.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
