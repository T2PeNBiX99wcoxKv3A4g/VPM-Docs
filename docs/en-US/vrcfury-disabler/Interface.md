# Interface

VRCFury Disabler shares one UI between two entry points:

- **Tools &gt; VRCFury Disabler** opens the standalone window (`VRCFuryDisablerWindow`, menu priority 1300, minimum size 460 × 360). Its in-view header title is hidden because the window tab already shows the localized title and icon.
- **Edit &gt; Preferences &gt; VRCFury Disabler** (on macOS: **Unity &gt; Preferences &gt; VRCFury Disabler**) opens the same view inside Unity Preferences as a per-user `SettingsProvider` with the keywords VRCFury, Disabler, Progress and Window. In Preferences the header title and icon are shown.

Both entry points build the same view (`VRCFuryDisablerView.Create`) and stay in sync: changing a toggle writes `EditorPrefs`, raises `VRCFuryDisablerSettings.Changed`, and every live view mirrors the value with `SetValueWithoutNotify`. Views unsubscribe when detached and resync all toggles when attached again.

![VRCFury Disabler window](/vrcfury-disabler/window-overview.png)

## Header and language picker

- The header shows the VRCFury Disabler icon (24 px) and title in the Preferences page, and the language picker at the right (`languageSlot`) in both entry points.
- The language picker comes from `io.github.ykysnk.localization` (`CreateLanguagePicker()`) and switches the UI text immediately between English (`en-US`), Japanese (`ja-JP`), Simplified Chinese (`zh-Hans`) and Traditional Chinese (`zh-Hant`). The menu path **Tools &gt; VRCFury Disabler** and the Preferences path stay in English.
- The window and Preferences title is localized through `label.vrcfury_disabler.window_title` and updates when the language changes.

## Top disclaimer

A read-only notice sits below the header and shows the localized `label.vrcfury_disabler.intro_notice` text: if you use and enable any feature of VRCFury Disabler, do not report issues to the official VRCFury maintainers; disable all features before reporting; every feature can be turned off. It is always visible and localized.

## Cards and group actions

Below the disclaimer are seven cards in `GroupOrder`: **Progress Window** (`window`), **Optimization** (`optimize`), **Fixes** (`fixes`), **Avatar Structure** (`avatar`), **Controllers & Animations** (`controllers`), **Menu, Assets & Physics** (`assets`) and **Auto Upgrades & Hooks** (`hooks`). Each card header has the localized group title on the left and two buttons at the top right:

- **Select all** (`label.vrcfury_disabler.select_all`) sets every toggle in that card to on.
- **Deselect all** (`label.vrcfury_disabler.deselect_all`) sets every toggle in that card to off.

Each button calls `VRCFuryDisablerSettings.SetMany(groupIds, true/false)` once for the card and then `Loader.SyncWithSettings()` once, so the whole card updates in a single settings change and a single patch reload.

![Category header actions](/vrcfury-disabler/group-actions.png)

The **Auto Upgrades & Hooks** card contains 90 switches: 10 general switches first, then the 80 per-hook switches in the order defined in `VRCFuryDisablerSettings.Toggles`, each with the red reload hint.

![Hooks card](/vrcfury-disabler/hooks-section.png)

## Toggle rows

Every toggle row shows:

1. A checkbox followed by the localized toggle label. The checkbox is drawn before the label; its value is loaded from `EditorPrefs` with `SetValueWithoutNotify` so building the UI does not trigger a change.
2. A three-line description below the checkbox and label, built from the `...:tooltip` string split on `\n`. The three lines always have the same meaning:
   - **Native:** what VRCFury normally does.
   - **Checked:** what happens when the switch is enabled.
   - **Impact:** the practical consequence or risk; this third line is colored yellow (`vrcf-disabler-toggle-impact`).
3. On the 83 switches with `RequiresReload = true`, a separate red line below the description: "Requires a script reload to take effect." (`label.vrcfury_disabler.requires_reload`, CSS class `vrcf-disabler-toggle-reload`). Reload wording is deliberately kept out of the three-line tooltip.

Changing a checkbox calls `VRCFuryDisablerSettings.Set(id, value)` and then `Loader.SyncWithSettings()`. The loader unpatches every patch it owns (`harmony.UnpatchAll(harmony.Id)`) and re-runs every patch group whose switch is on, so with every switch off the package owns 0 Harmony patches and turning a switch off restores VRCFury's native behavior.

## Related pages

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Reloading](./Reloading.md)
