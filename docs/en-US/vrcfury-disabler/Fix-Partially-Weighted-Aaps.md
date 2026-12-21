# Disable weighted AAP protection

**Disable weighted AAP protection** is a switch in the **Controllers & Animations** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury adds zero-weight protection clips to blend trees that partially drive Animator Parameter (AAP) values, so partial weights do not overwrite parameter defaults with wrong blend percentages.

## What happens when the switch is enabled

Those protection clips are not added.

`Editor/Patches/FixPartiallyWeightedAapsPatch.cs` (`FixPartiallyWeightedAapsPatch.SkipFixPartiallyWeightedAaps`) patches `VF.Service.FixPartiallyWeightedAapsService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Partial blend trees that animate AAP values can cause unexpected pose/material/toggle changes when their weight is below 100%; only disable if you do not animate AAP values that way.

## When to use it

This card covers how VRCFury rewrites controllers, parameters, blend trees and menus. The built controllers or sync cost can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_partially_weighted_aaps` / `io.github.ykysnk.vrcfury-disabler.fix_partially_weighted_aaps` |
| UI card | Controllers & Animations (`controllers`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixPartiallyWeightedAapsPatch.cs` |
| Patch class | `FixPartiallyWeightedAapsPatch.SkipFixPartiallyWeightedAaps` |
| Patched VRCFury class & method | `VF.Service.FixPartiallyWeightedAapsService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable AAP parameter unsyncing](./Unsync-AAP-Parameters.md)
- [Disable VRChat global unsyncing](./Unsync-VRC-Globals.md)
- [Disable local-only driver splitting](./Local-Synced-Drivers.md)
- [Disable animation tree flattening](./Flatten-Trees.md)
- [Disable Layer to Tree optimizing](./Layer-To-Tree.md)
- [Disable blend tree length fix](./Fix-Tree-Length.md)
- [Disable empty motion filling](./Fix-Empty-Motion.md)
- [Disable descriptor blendshape separation](./Separate-Descriptor-Blendshapes.md)
- [Disable Action conflict resolver](./Action-Conflict-Resolver.md)
- [Disable tracking conflict resolver](./Tracking-Conflict-Resolver.md)
- [Disable menu sorting and cleanup](./Finalize-Menu.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
