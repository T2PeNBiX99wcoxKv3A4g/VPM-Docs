# Disable VRCFury progress window

**Disable VRCFury progress window** is a switch in the **Progress Window** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury opens its own custom progress popup during avatar and world builds and repaints it for each step.

## What happens when the switch is enabled

That popup is not created; progress is sent to Unity's built-in progress bar and Console log instead, and the bar is cleared when the build ends.

`Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs` (`VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch`) patches `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process`. The transpiler rewrites the method's IL while keeping the same overall step. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Avoids custom-window focus, leak, or upload-blocking issues without changing the built result; batch-mode builds stay silent.

## When to use it

This card only affects VRCFury's build-time progress UI (and its logging), not the built avatar or world.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

> **Note:** Removes VRCFury's custom progress window during avatar and world builds. Enable this if the native window leaks or prevents uploading. Changes apply to the next build.

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `progress-window-rewrite` / `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite` |
| UI card | Progress Window (`window`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs` |
| Patch class | `VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch` |
| Patched VRCFury class & method | `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process` |
| Patch type | Transpiler |

## Related switches

There are no other switches in this card.

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
