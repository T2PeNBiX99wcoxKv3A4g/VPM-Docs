# Disable SPS menu moving

**Disable SPS menu moving** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

On every VRCFury avatar build, VRCFury moves root Holes, Sockets, and SPS menus into the SPS menu, overwrites the SPS menu icon with its own icon, and adds an SPS Legacy Mode toggle if legacy haptics are present, even if you never used SPS.

## What happens when the switch is enabled

All of that SPS menu moving and icon overwriting is skipped.

`Editor/Patches/SpsMenuMovePatch.cs` (`SpsMenuMovePatch.SkipSpsMenuMove`) patches `VF.Service.SpsOptionsService.MoveMenus`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Your Holes/Sockets/SPS folders and icon stay untouched and unrelated folders named Holes/Sockets are safe, but if you use SPS its generated Holes/Sockets menus may stay at the root and the Legacy Mode toggle will not be added automatically.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `sps_menu_move` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/SpsMenuMovePatch.cs` |
| Patch class | `SpsMenuMovePatch.SkipSpsMenuMove` |
| Patched VRCFury class & method | `VF.Service.SpsOptionsService.MoveMenus` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
