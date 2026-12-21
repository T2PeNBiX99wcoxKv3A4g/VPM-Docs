# Disable debug parameter adding

**Disable debug parameter adding** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury adds unsynced VF debug parameters to the avatar's expression parameters for debugging VRCFury build/state info.

## What happens when the switch is enabled

No debug parameters are added.

`Editor/Patches/AddDebugParameterPatch.cs` (`AddDebugParameterPatch.SkipAddDebugParameter`) patches `VF.Service.AddDebugParamService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

The expression parameter list stays cleaner and uses fewer parameter slots, but VRCFury debug tools/views that look for VF debug parameters may not find them; normal avatar behavior is unchanged.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `add_debug_parameter` / `io.github.ykysnk.vrcfury-disabler.add_debug_parameter` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/AddDebugParameterPatch.cs` |
| Patch class | `AddDebugParameterPatch.SkipAddDebugParameter` |
| Patched VRCFury class & method | `VF.Service.AddDebugParamService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
