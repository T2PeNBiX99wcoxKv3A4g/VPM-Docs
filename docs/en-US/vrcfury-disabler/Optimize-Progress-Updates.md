# Optimize progress updates

**Optimize progress updates** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

Every build action updates the progress window text/bar and writes a progress log line, so a build with thousands of actions triggers thousands of UI repaints and log entries.

## What happens when the switch is enabled

Progress UI updates and progress logs are throttled to about 20 updates per second, while 0% and 100% are always shown; works with both the custom VRCFury window and the rewritten native progress bar.

`Editor/Patches/OptimizeProgressUpdatesPatch.cs`, `Editor/Patches/ProgressThrottle.cs` (`OptimizeProgressUpdatesPatch.ThrottleProgressWindowUpdates`) patches `VF.VRCFProgressWindow.Progress`, `ProgressWindowRewriteUtility.ProgressReplace`. The prefix drops intermediate calls to throttle updates. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Less UI overhead and console spam during fast build steps; intermediate progress messages may be skipped, but final progress and build results are unchanged.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `optimize_progress_updates` / `io.github.ykysnk.vrcfury-disabler.optimize_progress_updates` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/OptimizeProgressUpdatesPatch.cs`, `Editor/Patches/ProgressThrottle.cs` |
| Patch class | `OptimizeProgressUpdatesPatch.ThrottleProgressWindowUpdates` |
| Patched VRCFury class & method | `VF.VRCFProgressWindow.Progress`, `ProgressWindowRewriteUtility.ProgressReplace` |
| Patch type | Prefix throttle |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
