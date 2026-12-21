# Only move SPS menus when SPS is used

**Only move SPS menus when SPS is used** is a switch in the **Fixes** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

SpsOptionsService.MoveMenus runs on every avatar build and moves root Holes, Sockets, and SPS menus into the SPS menu and overwrites the SPS icon even when the avatar has no VRCFury SPS plugs, sockets, or SPS Options component.

## What happens when the switch is enabled

Menu moving and icon setup are skipped when the avatar has no VRCFuryHapticPlug, VRCFuryHapticSocket, or SPS Options feature; builds that actually use SPS keep the normal menu moving and Legacy Mode behavior.

`Editor/Patches/SpsMenuMovePatch.cs` (`SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed`) patches `VF.Service.SpsOptionsService.MoveMenus`. The prefix skips the original VRCFury method only under specific conditions. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Avatars without SPS leave unrelated Holes/Sockets/SPS menus and icons untouched; avatars with SPS components still get their menu generated and moved normally.

## When to use it

This card contains logic fixes and narrower skip switches that change edge-case VRCFury behavior. Read the impact carefully because the built result can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `sps_menu_move_only_when_used` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move_only_when_used` |
| UI card | Fixes (`fixes`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/SpsMenuMovePatch.cs` |
| Patch class | `SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed` |
| Patched VRCFury class & method | `VF.Service.SpsOptionsService.MoveMenus` |
| Patch type | Conditional prefix skip |

## Related switches

Other switches in the same card:

- [Keep Gesture parameter layers in Gesture](./Fix-Gesture-Parameter-Layers.md)
- [Fix duplicate avatar debug hashes](./Fix-Debug-HashSet.md)
- [Fix .dup. menu folder parsing](./Fix-Menu-Dup-Folder.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
