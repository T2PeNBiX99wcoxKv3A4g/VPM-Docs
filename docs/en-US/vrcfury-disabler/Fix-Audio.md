# Disable avatar audio fix

**Disable avatar audio fix** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury clones audio clips for background loading and removes audio settings that mobile VRChat does not support.

## What happens when the switch is enabled

Original audio clips and settings are kept unchanged.

`Editor/Patches/FixAudioPatch.cs` (`FixAudioPatch.SkipFixAudio`) patches `VF.Service.FixAudioService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Audio may fail to load, play silently, or be rejected on Android/iOS, and background-loaded sounds may stutter; original audio assets stay untouched if you need them for other uses.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_audio` / `io.github.ykysnk.vrcfury-disabler.fix_audio` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixAudioPatch.cs` |
| Patch class | `FixAudioPatch.SkipFixAudio` |
| Patched VRCFury class & method | `VF.Service.FixAudioService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
