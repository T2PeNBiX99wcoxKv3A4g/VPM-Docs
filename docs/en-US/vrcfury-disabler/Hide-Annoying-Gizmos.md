# Disable added gizmo hiding

**Disable added gizmo hiding** is a switch in the **Menu, Assets & Physics** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury adds VRCFuryHideGizmoUnlessSelected to newly created contacts, lights, and PhysBones so their scene gizmos are hidden until you select the object.

## What happens when the switch is enabled

Those helper components are not added.

`Editor/Patches/HideAnnoyingGizmosPatch.cs` (`HideAnnoyingGizmosPatch`) patches `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Newly added contacts, lights, and PhysBones show their gizmos in the Scene view and can clutter it, but runtime behavior and built avatar are unchanged; hide or delete the components manually if needed.

## When to use it

This card covers menus, textures, audio, physics, debug helpers and SPS menu handling that VRCFury processes in the built avatar or scene.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hide_annoying_gizmos` / `io.github.ykysnk.vrcfury-disabler.hide_annoying_gizmos` |
| UI card | Menu, Assets & Physics (`assets`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/HideAnnoyingGizmosPatch.cs` |
| Patch class | `HideAnnoyingGizmosPatch` |
| Patched VRCFury class & method | `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
