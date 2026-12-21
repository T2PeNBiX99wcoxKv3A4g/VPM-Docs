# Disable VRCConstraint upgrade

**Disable VRCConstraint upgrade** is a switch in the **Auto Upgrades & Hooks** card of VRCFury Disabler. It is off by default, is stored per user in `EditorPrefs`, and is implemented as an opt-in Harmony patch on VRCFury.

## What VRCFury does natively

VRCFury automatically converts supported Unity constraints (Parent, Position, Rotation, Aim, LookAt) to VRCConstraints for better performance and VRChat compatibility.

## What happens when the switch is enabled

Unity constraints are left as-is.

`Editor/Patches/UpgradeToVrcConstraintsPatch.cs` (`UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints`) patches `VF.Service.UpgradeToVrcConstraintsService.Apply`. The prefix returns `false` and skips the original VRCFury method entirely. The shared `Loader` applies patches whenever settings change; turning the switch off removes them and restores VRCFury's native behavior.

When the switch is off (the default), none of these patches are applied and VRCFury keeps the native behavior described above.

## Impact and risks

The avatar keeps standard Unity constraints, which can be slower and cannot use VRCConstraint-only features, though existing behavior should remain; convert them manually if you later need VRCConstraints.

## When to use it

This card holds auto-upgrade switches and VRCFury's editor hooks. Switches with the red reload hint need a script reload to take effect.

- Enable it when the native behavior causes a concrete problem for your avatar or workflow that the checked behavior above solves, and you accept the impact described on this page.
- Keep it off for ordinary VRCFury builds, or turn it back off if the impact appears; disabling restores VRCFury's native behavior (after a script reload where the switch requires one).

## Technical details

| Setting | Value |
| --- | --- |
| Toggle ID | `upgrade_to_vrc_constraints` / `io.github.ykysnk.vrcfury-disabler.upgrade_to_vrc_constraints` |
| UI card | Auto Upgrades & Hooks (`hooks`) |
| Default state | Off |
| Script reload | Not required |
| Patch file | `Editor/Patches/UpgradeToVrcConstraintsPatch.cs` |
| Patch class | `UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints` |
| Patched VRCFury class & method | `VF.Service.UpgradeToVrcConstraintsService.Apply` |
| Patch type | Prefix skip |

## Related switches

Other switches in the same card:

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

See also: [Overview](./Overview.md) · [Interface](./Interface.md) · [Reloading](./Reloading.md)
