# Fix duplicate avatar debug hashes

**Fix duplicate avatar debug hashes** is a switch in the **Fixes** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

RebuildDebugHashes appends state hashes to avatar.animationHashSet without clearing the list first, so repeated test builds and play sessions keep adding duplicates and grow the saved descriptor data.

## What happens when the switch is enabled

Existing debug hashes are cleared and duplicate entries are removed before the same state map is rebuilt.

`Editor/Patches/FixDebugHashSetPatch.cs` (`FixDebugHashSetPatch.RebuildDebugHashes`) patches `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes`. The prefix and postfix repair the data around the original method. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

The debug panel still maps states correctly, while stale duplicates and unnecessary descriptor bloat are removed; runtime behavior is unchanged.

## When to use it

This card contains logic fixes and narrower skip switches that change edge-case VRCFury behavior. Read the impact carefully because the built result can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_debug_hashset` / `io.github.ykysnk.vrcfury-disabler.fix_debug_hashset` |
| UI card | Fixes (`fixes`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixDebugHashSetPatch.cs` |
| Patch class | `FixDebugHashSetPatch.RebuildDebugHashes` |
| Patched VRCFury class & method | `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes` |
| Patch type | Prefix + Postfix repair |

## Related switches

Other switches in the same card:

- [Keep Gesture parameter layers in Gesture](./Fix-Gesture-Parameter-Layers.md)
- [Fix .dup. menu folder parsing](./Fix-Menu-Dup-Folder.md)
- [Only move SPS menus when SPS is used](./SPS-Menu-Move-Only-When-Used.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
