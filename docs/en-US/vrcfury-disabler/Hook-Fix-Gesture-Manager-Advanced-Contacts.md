# Disable Gesture Manager advanced contacts fix

**Disable Gesture Manager advanced contacts fix** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Routes advanced contact outputs through Gesture Manager on builds without native bindings.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/VFInitFilterPatch.cs` (`VFInitFilterPatch.SkipDisabledHook`) patches `VF.Hooks.VFInitHook.IsValid`. While this switch is on, the prefix returns `false` for the hook class `VF.Hooks.GestureManagerFixes.FixGestureManagerAdvancedContactsHook`, so VRCFury skips initializing that hook the next time scripts load. The switch is marked as requiring a script reload because hook initialization happens on load.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Older Av3Emulator or Gesture Manager builds may show wrong advanced contacts, sync time, or player IDs in Play Mode.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_fix_gesture_manager_advanced_contacts` / `io.github.ykysnk.vrcfury-disabler.hook_fix_gesture_manager_advanced_contacts` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/VFInitFilterPatch.cs` |
| Patch class | `VFInitFilterPatch.SkipDisabledHook` |
| Patched VRCFury class & method | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.GestureManagerFixes.FixGestureManagerAdvancedContactsHook` |
| Patch type | Hook filter prefix |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [Disable Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [Disable Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [Disable CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [Disable Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)
- [Disable AudioLink Play Mode refresh](./Hook-Audio-Link-Play-Mode-Refresh.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
