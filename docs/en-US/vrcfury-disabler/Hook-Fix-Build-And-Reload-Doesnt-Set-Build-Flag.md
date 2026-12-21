# Disable World build flag on Build and Reload

**Disable World build flag on Build and Reload** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Keeps the SDK build type flag set during world Build and Reload.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.VrcsdkFixes.FixBuildAndReloadDoesntSetBuildFlagHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

World projects may hit the original SDK/ClientSim/UdonSharp bug this patch fixes.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_fix_build_and_reload_doesnt_set_build_flag` / `io.github.ykysnk.vrcfury-disabler.hook_fix_build_and_reload_doesnt_set_build_flag` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixBuildAndReloadDoesntSetBuildFlagHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable Restore Udon materials for Play Mode](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [Disable ClientSim EditorOnly cleanup timing fix](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [Disable ClientSim networking reset fix](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [Disable ClientSim player storage save gate](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [Disable Disable UdonBehaviour OnDisable in teardown](./Hook-Disable-Udon-Behaviour-On-Disable-Outside-Playmode.md)
- [Disable Speed up UdonSharp upgrades](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [Disable Suppress Udon console spam](./Hook-Suppress-Udon-Console-Spam.md)
- [Disable UdonSharp script creation path fix](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [Disable UdonSharp inspector first-draw fix](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [Disable Udon serialization null crash fix](./Hook-Value-Cannot-Be-Null-Fix.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
