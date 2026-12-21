# Fix .dup. menu folder parsing

**Fix .dup. menu folder parsing** is a switch in the **Fixes** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury treats any menu folder name containing .dup. as a duplicate-folder index; literal names like Gear.dup.Backup throw FormatException and negative suffixes like A.dup.-1 throw IndexOutOfRangeException, aborting the build.

## What happens when the switch is enabled

.dup. is parsed as syntax only when followed by a non-negative integer; all other names are treated as normal folder names.

`Editor/Patches/MenuManagerPatch.cs` (`MenuManagerPatch.GetSubmenu`) patches `VF.Utils.MenuManager.GetSubmenu`. The transpiler rewrites the method's IL while keeping the same overall step. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Paths with literal .dup. names no longer crash, and valid .dup.0/.dup.1 duplicate syntax keeps working exactly as before.

## When to use it

This card contains logic fixes and narrower skip switches that change edge-case VRCFury behavior. Read the impact carefully because the built result can differ from native VRCFury.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `fix_menu_dup_folder` / `io.github.ykysnk.vrcfury-disabler.fix_menu_dup_folder` |
| UI card | Fixes (`fixes`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/MenuManagerPatch.cs` |
| Patch class | `MenuManagerPatch.GetSubmenu` |
| Patched VRCFury class & method | `VF.Utils.MenuManager.GetSubmenu` |
| Patch type | Transpiler |

## Related switches

Other switches in the same card:

- [Keep Gesture parameter layers in Gesture](./Fix-Gesture-Parameter-Layers.md)
- [Fix duplicate avatar debug hashes](./Fix-Debug-HashSet.md)
- [Only move SPS menus when SPS is used](./SPS-Menu-Move-Only-When-Used.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
