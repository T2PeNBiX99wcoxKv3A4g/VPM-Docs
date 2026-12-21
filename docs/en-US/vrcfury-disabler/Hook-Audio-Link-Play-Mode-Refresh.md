# Disable AudioLink Play Mode refresh

**Disable AudioLink Play Mode refresh** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Restarts active AudioLink objects after play-mode builds so new renderers attach.

## What happens when the switch is enabled

This VRCFury hook is not initialized when scripts reload.

`Editor/Patches/AudioLinkPlayModeRefreshPatch.cs` (`AudioLinkPlayModeRefreshPatch.SkipAudioLinkRefresh`) patches `VF.Hooks.AudioLinkFixes.AudioLinkPlayModeRefreshHook.Process` with a Harmony prefix that skips the hook while the switch is on. The switch is marked as requiring a script reload in the UI, matching how hooks initialize on load; reload scripts to apply the change cleanly.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Third-party tools may miss refresh/fix behavior and test builds may run extra upload callbacks.

## When to use it

This is a documentation-only subgroup of the single **Auto Upgrades & Hooks** card in the Unity UI. Every per-hook switch is off by default, shows the red reload hint, and takes effect after a script reload.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `hook_audio_link_play_mode_refresh` / `io.github.ykysnk.vrcfury-disabler.hook_audio_link_play_mode_refresh` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Required |
| Patch file | `Editor/Patches/AudioLinkPlayModeRefreshPatch.cs` |
| Patch class | `AudioLinkPlayModeRefreshPatch.SkipAudioLinkRefresh` |
| Patched VRCFury class & method | `VF.Hooks.AudioLinkFixes.AudioLinkPlayModeRefreshHook.Process` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same hook subgroup:

Hook groups are a documentation-only split of the single **Auto Upgrades & Hooks** card in the Unity UI; every per-hook switch is in that one card.

- [Disable Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [Disable Gesture Manager advanced contacts fix](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [Disable Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [Disable Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [Disable CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [Disable Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
