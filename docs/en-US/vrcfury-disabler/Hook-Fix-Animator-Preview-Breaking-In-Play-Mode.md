# Disable Animator preview in Play Mode fix

**Disable Animator preview in Play Mode fix** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Routes Animator preview queries through the correct playable layer in Play Mode.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.UnityFixes.FixAnimatorPreviewBreakingInPlayModeHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Unity editor menus/UI return to native behavior, so VRCFury UI conveniences and fixes disappear.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_fix_animator_preview_breaking_in_play_mode` / `io.github.ykysnk.vrcfury-disabler.hook_fix_animator_preview_breaking_in_play_mode` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.FixAnimatorPreviewBreakingInPlayModeHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable VRCFury editor menus](./Hook-Editor-Menu.md)
- [Disable Avatar Add Component menu cleanup](./Hook-Avatar-Component-Menu.md)
- [Disable Compact collapsed inspector headers](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [Disable Cache BlendTree editor ranges](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [Disable Animator layer scroll fix](./Hook-Fix-Animator-Layer-Scroll.md)
- [Disable BlendTree parameter sync optimization](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [Disable Focus Project on asset ping](./Hook-Focus-Project-On-Asset-Ping.md)
- [Disable InputField validate during refresh fix](./Hook-Input-Field-On-Validate-During-Refresh.md)
- [Disable Open sub-asset clip in Animation window](./Hook-Open-Animation-Clip.md)
- [Disable Prevent state drag in live link](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [Disable Release disposed list binding fix](./Hook-Release-Disposed-List-Binding.md)
- [Disable SPS selection outline filter](./Hook-SPS-Selection-Outline.md)
- [Disable Duplicate Animator window fix](./Hook-Fix-Dup-Animator-Window.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
