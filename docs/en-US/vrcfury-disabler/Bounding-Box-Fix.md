# Disable bounding box fix

**Disable bounding box fix** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury expands SkinnedMeshRenderer bounds so deformed meshes, SPS interactions, and moving bones stay inside the bounding box and are not culled away by VRChat.

## What happens when the switch is enabled

Bounding boxes are left as authored.

`Editor/Patches/BoundingBoxFixPatch.cs` (`BoundingBoxFixPatch.SkipBoundingBoxFix`) patches `VF.Service.BoundingBoxFixService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Parts of the avatar may suddenly disappear at the edge of the camera view if a skinned mesh's bounds are too small, especially during animations or SPS use; set bounds manually if you disable this.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `bounding_box_fix` / `io.github.ykysnk.vrcfury-disabler.bounding_box_fix` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/BoundingBoxFixPatch.cs` |
| Patch class | `BoundingBoxFixPatch.SkipBoundingBoxFix` |
| Patched VRCFury class & method | `VF.Service.BoundingBoxFixService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
