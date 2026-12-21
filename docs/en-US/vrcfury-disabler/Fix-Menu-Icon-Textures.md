# Disable menu icon optimization

**Disable menu icon optimization** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury resizes menu icons to at most 256x256, enables compression, clones textures when importer defaults need fixing, and removes corrupted icons to satisfy VRChat's menu icon checks.

## What happens when the switch is enabled

Original icon textures and importer settings are kept.

`Editor/Patches/FixMenuIconTexturesPatch.cs` (`FixMenuIconTexturesPatch.SkipFixMenuIconTextures`) patches `VF.Service.FixMenuIconTexturesService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

VRChat upload validation may reject oversized or uncompressed menu icons, and corrupted icons may remain, but your original textures are untouched.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_menu_icon_textures` / `io.github.ykysnk.vrcfury-disabler.fix_menu_icon_textures` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixMenuIconTexturesPatch.cs` |
| Patch class | `FixMenuIconTexturesPatch.SkipFixMenuIconTextures` |
| Patched VRCFury class & method | `VF.Service.FixMenuIconTexturesService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
