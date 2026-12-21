# Disable animation binding report

**Disable animation binding report** is a switch in the **Optimization** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

During editor builds (not official uploads) VRCFury scans every controller, state, clip, and runtime driver, adds VRCFuryDebugInfo components to animated objects, and writes a binding-change build report.

## What happens when the switch is enabled

All of that collection, recording, debug-component adding, and report writing is skipped.

`Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs` (`AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording`) patches `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

Speeds up editor/test builds and avoids extra debug components on avatar objects; the Inspector's 'what animates this' debug info and the build-report section are no longer generated, but the built avatar and VRChat upload are unaffected.

## When to use it

This card contains performance switches. The built result should match native VRCFury; enable them to reduce build time, editor overhead or console noise.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `disable_animation_binding_report` / `io.github.ykysnk.vrcfury-disabler.disable_animation_binding_report` |
| UI card | Optimization (`optimize`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs` |
| Patch class | `AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording` |
| Patched VRCFury class & method | `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
