# Disable particle system fix

**Disable particle system fix** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury adjusts ParticleSystem stop actions and turns off TrailRenderer autodestruct so particles and trails stop/clean up correctly in VRChat without being destroyed too early.

## What happens when the switch is enabled

Those particle and trail settings are left as authored.

`Editor/Patches/FixParticleSystemsPatch.cs` (`FixParticleSystemsPatch.SkipFixParticleSystems`) patches `VF.Service.ParticleSystemFixService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Particles may freeze, vanish, or keep playing unexpectedly, and trail renderers may be destroyed before VRChat uses them; disable only if your own particle/trail setup already handles these cases.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_particle_systems` / `io.github.ykysnk.vrcfury-disabler.fix_particle_systems` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixParticleSystemsPatch.cs` |
| Patch class | `FixParticleSystemsPatch.SkipFixParticleSystems` |
| Patched VRCFury class & method | `VF.Service.ParticleSystemFixService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
