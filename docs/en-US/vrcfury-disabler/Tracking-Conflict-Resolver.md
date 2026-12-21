# Disable tracking conflict resolver

**Disable tracking conflict resolver** is a switch in the **Controllers & Animations** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury merges TrackingControl behaviours into a generated tracking layer so multiple tracking controls do not overwrite each other.

## What happens when the switch is enabled

TrackingControl behaviours stay separate as authored.

`Editor/Patches/TrackingConflictResolverPatch.cs` (`TrackingConflictResolverPatch.SkipTrackingConflictResolver`) patches `VF.Service.TrackingConflictResolverService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Overlapping tracking controls may conflict and only one may win, causing tracking state to reset or change unexpectedly; disable only if a single system manages tracking controls.

## When to use it

This card covers how VRCFury rewrites controllers, parameters, blend trees and menus. The built controllers or sync cost can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `tracking_conflict_resolver` / `io.github.ykysnk.vrcfury-disabler.tracking_conflict_resolver` |
| UI card | Controllers & Animations (`controllers`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/TrackingConflictResolverPatch.cs` |
| Patch class | `TrackingConflictResolverPatch.SkipTrackingConflictResolver` |
| Patched VRCFury class & method | `VF.Service.TrackingConflictResolverService.Apply` |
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
- [Disable menu sorting and cleanup](./Finalize-Menu.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
