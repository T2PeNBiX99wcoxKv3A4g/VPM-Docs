# Disable Skip postprocessors for VRCFury writes

**Disable Skip postprocessors for VRCFury writes** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Suppresses asset postprocessors while VRCFury writes its own generated assets.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Unity may hit the original editor bug this patch fixes, or run extra postprocessors during VRCFury writes.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_skip_asset_postprocessors_for_vrcf_asset_writes` / `io.github.ykysnk.vrcfury-disabler.hook_skip_asset_postprocessors_for_vrcf_asset_writes` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [Disable Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [Disable Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [Disable Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [Disable Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [Disable Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
