# Disable PhysBone animation enabling

**Disable PhysBone animation enabling** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury sets isAnimated on PhysBones rooted on humanoid bones or the avatar root so VRChat keeps updating them when animation moves those bones.

## What happens when the switch is enabled

IsAnimated is left as you authored it.

`Editor/Patches/FixAnimatedPhysbonesPatch.cs` (`FixAnimatedPhysbonesPatch.SkipFixAnimatedPhysbones`) patches `VF.Service.FixAnimatedPhysbonesService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

PhysBones on animated humanoid bones may not follow the movement or collide correctly in VRChat; disable only if you intentionally control isAnimated yourself.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_animated_physbones` / `io.github.ykysnk.vrcfury-disabler.fix_animated_physbones` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixAnimatedPhysbonesPatch.cs` |
| Patch class | `FixAnimatedPhysbonesPatch.SkipFixAnimatedPhysbones` |
| Patched VRCFury class & method | `VF.Service.FixAnimatedPhysbonesService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
