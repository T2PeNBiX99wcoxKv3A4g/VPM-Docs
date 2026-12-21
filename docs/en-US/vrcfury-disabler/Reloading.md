# Reloading

83 of the 139 switches are marked `RequiresReload = true`: the 80 per-hook switches in the **Auto Upgrades & Hooks** card, plus `sane_unity_settings`, `playmode_settings` and `keep_editoronly_longer`. The other 56 switches apply as soon as the patch loader re-syncs and do not show the red hint or trigger the banner.

![Reload banner](/vrcfury-disabler/reload-banner.png)

## Why these switches need a reload

The 80 per-hook switches control VRCFury's self-installed hooks. For 78 of them, `VFInitFilterPatch` patches `VF.Hooks.VFInitHook.IsValid` and makes it return `false` for the selected hook class. VRCFury calls `IsValid` while initializing hooks when scripts load, so that decision is only read during a script reload. The other two per-hook switches patch `AudioLinkPlayModeRefreshHook.Process` and `FixParallelImportSettingsHook.Init` directly, but the UI still marks them `RequiresReload` because hooks initialize on load. The three startup switches (`sane_unity_settings`, `playmode_settings`, `keep_editoronly_longer`) patch VRCFury hooks that run at editor startup or script load, so they also need a reload.

The remaining switches patch VRCFury build steps, services or editor methods that are looked up each time they run; the shared `Loader` re-applies patches immediately when the settings change, so they take effect without reloading scripts.

## Pending reload detection

`VRCFuryDisablerSettings` keeps a domain-load baseline for reload-required switches:

1. On the first access to settings (or the first `Set` / `SetMany` call), `EnsureReloadBaseline()` records the current `EditorPrefs` value of every toggle with `RequiresReload = true` in `_reloadBaseline` and sets `_hasPendingReload = false`.
2. Every `Set` or `SetMany` writes `EditorPrefs`, raises `Changed`, and calls `UpdatePendingReload()`. `UpdatePendingReload()` compares the current `EditorPrefs` value of each reload-required switch with its baseline value. If any differs, `_hasPendingReload` becomes `true` and `PendingReloadChanged` is raised; if all match again, it becomes `false` and the event is raised again.
3. `HasPendingReload` performs the same comparison lazily on read, so it is always current even before an event arrives.

## The reload banner

When `HasPendingReload` is true, a red banner (`reloadBar`, styled with a red-tinted background and border) appears directly below the top disclaimer in both the window and the Preferences page. It contains:

- The localized message `label.vrcfury_disabler.reload_pending` ("Changes require a script reload to take effect.").
- A **Reload Scripts** button (`label.vrcfury_disabler.reload_scripts`) that calls `EditorUtility.RequestScriptReload()`.

Both views subscribe to `PendingReloadChanged` and refresh the banner (`DisplayStyle.Flex` or `DisplayStyle.None`) on attach, detach and settings change, so the banner appears and disappears in both entry points together.

## Clearing the banner without reloading

Because pending state is a comparison against the domain-load baseline, toggling a reload-required switch back to the value it had when scripts last loaded clears the banner immediately. For example, if you turn a hook switch on and then turn it off again before reloading, the value matches the baseline and no reload is needed. Toggling a different reload-required switch does not clear the banner while any other switch still differs from the baseline.

## Clearing the banner with a reload

A manual script reload (the **Reload Scripts** button, or any script change or action that causes a domain reload) recreates the static state: the next settings access captures a fresh baseline from the current `EditorPrefs` values, `_hasPendingReload` starts `false`, and VRCFury's hook initialization runs with the new switch values. The banner then stays hidden until a reload-required switch is changed again.

## Related pages

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Interface](./Interface.md)
