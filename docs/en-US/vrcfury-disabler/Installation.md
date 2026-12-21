# Installation

VRCFury Disabler is the VPM package `io.github.ykysnk.vrcfury-disabler`. It is distributed through the VPM repository listing at <https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/>; the source and releases are on [GitHub](https://github.com/T2PeNBiX99wcoxKv3A4g/VPM.VRCFuryDisabler).

## Install with a VPM client

1. Add the repository listing `https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/index.json` in ALCOM (**Add Repository** in the VPM repositories settings) or with the VPM CLI.
2. Install **VRCFury Disabler** (`io.github.ykysnk.vrcfury-disabler`) into the Unity project from the package list.
3. Let VPM resolve the dependencies; they are installed together with the package.

## Requirements

- **Unity 2022.3** or newer (`"unity": "2022.3"` in `package.json`).
- **VRCFury** (`com.vrcfury.vrcfury`) **1.1384.0 or newer**. Every patch target is resolved by reflection with full type and method names, and VRCFury assemblies are never referenced at compile time. If a VRCFury update changes a target, the missing target is logged as a warning by the utilities patch framework and that switch simply has no effect.
- **Editor-only**: the assembly compiles only for the Editor (`includePlatforms: ["Editor"]`) and adds no runtime components or assets to the avatar or world.
- **VRChat SDK packages** are optional. The editor assembly declares version defines for `com.vrchat.base` (`VRCF_DISABLER_BASE`), `com.vrchat.avatars` (`VRCF_DISABLER_AVATARS`) and `com.vrchat.worlds` (`VRCF_DISABLER_WORLDS`): the avatar and world progress-window patches are compiled only when the matching SDK package is present. The other switches work without those SDK packages.

## Dependencies

All three dependencies are declared as VPM dependencies in `package.json` and are installed automatically with the package:

| Package | Minimum version | Why |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | `PatchLoader`, `Patch<T>` / `PatchMethod<T>`, reflection helpers, `ExportsPatchLoader` and logging used by the patch loader. |
| `io.github.ykysnk.localization` | `1.1.0` | Localized window and Preferences text, the header language picker and live text binding via `UpdateHelper`. |
| `com.vrcfury.vrcfury` | `1.1384.0` | The package being patched; its classes and methods are looked up by full name at runtime. |

The patch loader is exported with `[assembly: ExportsPatchLoader(typeof(Loader))]` and its Harmony id is `io.github.ykysnk.vrcfury-disabler.patches`.

## Where settings live

Every switch is a boolean stored per user in Unity's `EditorPrefs` under the key prefix `io.github.ykysnk.vrcfury-disabler.` followed by the toggle ID, for example `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite`. All keys default to `false` (off).

- `EditorPrefs` is shared across every Unity project opened by the same user and editor installation. It is not stored in the project and is not committed to version control.
- The standalone window and the Preferences page read and write the same keys, so they always show the same values. Changing a switch in one view updates the other live.
- The selected UI language is stored by `io.github.ykysnk.localization` for the package id `io.github.ykysnk.vrcfury-disabler`.
- Uninstalling the package does not remove the `EditorPrefs` keys. Turn switches off (or use each card's **Deselect all** button) before uninstalling if you want a clean state.

## After installing

- Open **Tools &gt; VRCFury Disabler** or **Edit &gt; Preferences &gt; VRCFury Disabler** (on macOS: **Unity &gt; Preferences &gt; VRCFury Disabler**).
- Every switch starts off, so installing the package changes nothing until you enable a switch.
- The top disclaimer, cards, **Select all** / **Deselect all** buttons and reload banner are described in [Interface](./Interface.md) and [Reloading](./Reloading.md).

## Updating

Update the package from your VPM client as usual. Because patch targets are resolved by full type and method names at runtime, a VRCFury update that renames or removes a target does not break compilation; the affected patch logs a missing-target warning and stays inactive until VRCFury Disabler is updated. If you want to report a problem while any switch is enabled, disable all features first; see the disclaimer in [Overview](./Overview.md).
