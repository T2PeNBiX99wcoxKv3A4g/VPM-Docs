# Keep Gesture parameter layers in Gesture

**Keep Gesture parameter layers in Gesture** is a switch in the **Fixes** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

FixGestureFxConflict only checks clip binding types (Muscle, AAP, or FX), so a Gesture layer whose clips only touch FX properties is treated as a misplaced FX layer and moved entirely to FX even if its transitions, blend trees, state parameters, or Parameter Drivers rely on parameters declared in the Gesture controller.

## What happens when the switch is enabled

Before moving such a layer, every parameter referenced by the layer is inspected too; if it uses a parameter declared on the Gesture controller, the layer is kept in both Gesture and FX, with parameter logic and behaviours kept in Gesture and FX bindings kept in FX.

`Editor/Patches/FixMasksServicePatch.cs` (`FixMasksServicePatch.KeepGestureParameterLayers`) patches `VF.Service.FixMasksService.FixGestureFxConflict`. The transpiler rewrites the method's IL while keeping the same overall step. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Gesture layers that read or modify Gesture controller parameters keep working in Gesture instead of losing access to those parameters, while true FX-only layers are still moved normally; only layers that depend on Gesture-declared parameters stay in both controllers.

## When to use it

This card contains logic fixes and narrower skip switches that change edge-case VRCFury behavior. Read the impact carefully because the built result can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_gesture_parameter_layers` / `io.github.ykysnk.vrcfury-disabler.fix_gesture_parameter_layers` |
| UI card | Fixes (`fixes`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/FixMasksServicePatch.cs` |
| Patch class | `FixMasksServicePatch.KeepGestureParameterLayers` |
| Patched VRCFury class & method | `VF.Service.FixMasksService.FixGestureFxConflict` |
| Patch type | Transpiler |

## Related switches

Other switches in the same card:

- [Fix duplicate avatar debug hashes](./Fix-Debug-HashSet.md)
- [Fix .dup. menu folder parsing](./Fix-Menu-Dup-Folder.md)
- [Only move SPS menus when SPS is used](./SPS-Menu-Move-Only-When-Used.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
