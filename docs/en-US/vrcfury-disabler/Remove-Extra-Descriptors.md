# Disable extra avatar removal

**Disable extra avatar removal** is a switch in the **Avatar Structure** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury deletes extra VRCAvatarDescriptor components from the avatar hierarchy so the SDK only sees one avatar descriptor.

## What happens when the switch is enabled

Extra descriptors are kept.

`Editor/Patches/RemoveExtraDescriptorsPatch.cs` (`RemoveExtraDescriptorsPatch.SkipRemoveExtraDescriptors`) patches `VF.Service.RemoveExtraDescriptorsService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Multiple descriptors can confuse VRChat SDK validation or make components attach to the wrong avatar/offset; keep this disabled only if you intentionally store inactive descriptors on the avatar.

## When to use it

This card covers the structural fixes VRCFury applies to avatars during a build. Disabling one leaves your authored data in place, so the built avatar can differ from native VRCFury output.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `remove_extra_descriptors` / `io.github.ykysnk.vrcfury-disabler.remove_extra_descriptors` |
| UI card | Avatar Structure (`avatar`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/RemoveExtraDescriptorsPatch.cs` |
| Patch class | `RemoveExtraDescriptorsPatch.SkipRemoveExtraDescriptors` |
| Patched VRCFury class & method | `VF.Service.RemoveExtraDescriptorsService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable Gesture/FX layer moving](./Gesture-FX-Layer-Move.md)
- [Disable mask and base layer auto-fix](./Mask-Base-Fix.md)
- [Disable automatic object renaming](./Animation-Safe-Rename.md)
- [Disable prefab override reverting](./Prefab-Override-Revert.md)
- [Disable Animator auto-fix](./Fix-Invalid-Animator.md)
- [Disable default Additive removal](./Remove-Default-Controllers.md)
- [Disable humanoid hips fix](./Fix-Humanoid-Hips.md)
- [Disable invalid layer array fix](./Fix-Invalid-Layers.md)
- [Disable unset playable layer filling](./Fill-Unset-Playable-Layers.md)
- [Disable empty animation cleanup](./Cleanup-Empty-Layers.md)
- [Disable Write Defaults repair](./Fix-Write-Defaults.md)
- [Disable controller parameter fix](./Fix-Bad-Controller-Params.md)
- [Disable duplicate controller renaming](./Unique-Controller-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
