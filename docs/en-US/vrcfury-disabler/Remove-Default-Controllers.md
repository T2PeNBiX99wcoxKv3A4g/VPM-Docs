# Disable default Additive removal

**Disable default Additive removal** is a switch in the **Avatar Structure** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury removes the SDK's default Additive controller from the avatar so it cannot add an extra additive animation layer on top of your setup.

## What happens when the switch is enabled

The default Additive controller is kept on the avatar.

`Editor/Patches/RemoveDefaultControllersPatch.cs` (`RemoveDefaultControllersPatch.SkipRemoveDefaultControllers`) patches `VF.Service.RemoveDefaultControllersService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

You may get an extra Additive animation layer (such as default VRChat pose/gesture additive motion) that conflicts with or doubles your animations; only use this if you intentionally want the default Additive controller.

## When to use it

This card covers the structural fixes VRCFury applies to avatars during a build. Disabling one leaves your authored data in place, so the built avatar can differ from native VRCFury output.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `remove_default_controllers` / `io.github.ykysnk.vrcfury-disabler.remove_default_controllers` |
| UI card | Avatar Structure (`avatar`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/RemoveDefaultControllersPatch.cs` |
| Patch class | `RemoveDefaultControllersPatch.SkipRemoveDefaultControllers` |
| Patched VRCFury class & method | `VF.Service.RemoveDefaultControllersService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable Gesture/FX layer moving](./Gesture-FX-Layer-Move.md)
- [Disable mask and base layer auto-fix](./Mask-Base-Fix.md)
- [Disable automatic object renaming](./Animation-Safe-Rename.md)
- [Disable prefab override reverting](./Prefab-Override-Revert.md)
- [Disable extra avatar removal](./Remove-Extra-Descriptors.md)
- [Disable Animator auto-fix](./Fix-Invalid-Animator.md)
- [Disable humanoid hips fix](./Fix-Humanoid-Hips.md)
- [Disable invalid layer array fix](./Fix-Invalid-Layers.md)
- [Disable unset playable layer filling](./Fill-Unset-Playable-Layers.md)
- [Disable empty animation cleanup](./Cleanup-Empty-Layers.md)
- [Disable Write Defaults repair](./Fix-Write-Defaults.md)
- [Disable controller parameter fix](./Fix-Bad-Controller-Params.md)
- [Disable duplicate controller renaming](./Unique-Controller-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
