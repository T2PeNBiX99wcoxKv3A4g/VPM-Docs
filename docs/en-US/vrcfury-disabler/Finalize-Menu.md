# Disable menu sorting and cleanup

**Disable menu sorting and cleanup** is a switch in the **Controllers & Animations** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury sorts menu controls, splits menus with more than 8 items into submenus, and removes invalid controls or parameters so the avatar menu meets VRChat limits.

## What happens when the switch is enabled

Menu order, item grouping, and invalid entries are left as authored.

`Editor/Patches/FinalizeMenuPatch.cs` (`FinalizeMenuPatch.SkipFinalizeMenu`) patches `VF.Service.FinalizeMenuService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Menus with too many items or bad entries may fail upload validation or show incorrectly, while your custom ordering stays untouched; fix the menu manually if needed.

## When to use it

This card covers how VRCFury rewrites controllers, parameters, blend trees and menus. The built controllers or sync cost can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `finalize_menu` / `io.github.ykysnk.vrcfury-disabler.finalize_menu` |
| UI card | Controllers & Animations (`controllers`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FinalizeMenuPatch.cs` |
| Patch class | `FinalizeMenuPatch.SkipFinalizeMenu` |
| Patched VRCFury class & method | `VF.Service.FinalizeMenuService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable AAP parameter unsyncing](./Unsync-AAP-Parameters.md)
- [Disable VRChat global unsyncing](./Unsync-VRC-Globals.md)
- [Disable local-only driver splitting](./Local-Synced-Drivers.md)
- [Disable animation tree flattening](./Flatten-Trees.md)
- [Disable Layer to Tree optimizing](./Layer-To-Tree.md)
- [Disable weighted AAP protection](./Fix-Partially-Weighted-Aaps.md)
- [Disable blend tree length fix](./Fix-Tree-Length.md)
- [Disable empty motion filling](./Fix-Empty-Motion.md)
- [Disable descriptor blendshape separation](./Separate-Descriptor-Blendshapes.md)
- [Disable Action conflict resolver](./Action-Conflict-Resolver.md)
- [Disable tracking conflict resolver](./Tracking-Conflict-Resolver.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
