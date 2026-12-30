# Console Window

The Console rewrite replaces Unity's native Console window content with a UI Toolkit view while keeping the native Console window, tab and log store. It adds search, collapsed duplicates, clickable file paths, per-entry line limits, a resizable detail panel and log font sizing.

Enable **Rewrite Console Window** in [Preferences](./Preferences.md). It is off by default; turning it off restores the native Console window.

![Console Window with toolbar, log entries and the detail panel](/ui-toolkit-patches/console-window.png)

## Toolbar

- **Clear** and its dropdown for **Clear on Play**, **Clear on Build** and **Clear on Recompile**.
- **Collapse** to merge duplicate logs, and **Error Pause** to stop play mode on errors.
- Editor / connected player dropdown and the **Settings** menu.
- **Search** field with an in-field clear button.
- Clickable **info**, **warning** and **error** counters that toggle the corresponding log filters.

## Log list

Each log block shows its severity icon and up to the configured number of single-line message and stack lines (default 4; 1 to 10 in Preferences). With **Collapse** enabled, duplicate entries show a count bubble. Log order is chronological by latest occurrence: when a duplicate log arrives, its block moves to the bottom and its timestamp updates.

The list follows new logs when already at the bottom and preserves the scroll position when scrolled up. Single-clicking a block selects it and selects/pings its object context when present; double-clicking opens its source file. The selected block stays highlighted.

## Detail panel

The resizable bottom detail panel shows the full selected log with wrapping, text selection/copy and clickable file-path hyperlinks that open the recorded file and line. Its toolbar carries **Copy Log** and **Open Source**; copied feedback is shown briefly. Hyperlinks appear only in the detail panel, not in list rows.

Right-click a log block for **Copy Log**, **Copy Message** (without timestamp or stack), **Open Source** and **Select Context Object**. Right-click empty list space to **Copy Visible Logs** or clear the Console.

## Keyboard and callstack modes

| Key | Action |
| --- | --- |
| `Ctrl+F` | Focus the search field |
| `Escape` | Clear the search (or close the current popup) |
| `Up` / `Down` | Move the selected log when a block is selected |
| `Enter` | Open the selected log's source file |
| `Ctrl+C` | Copy the selected log |

**Strip logging callstack** has three modes:

- **None**: leaves the stack untouched.
- **Strip logging callstack**: removes frames whose methods are marked `HideInCallstack` or `StackTraceHidden`, extending Unity-like stripping to both attributes.
- **Move hidden frames to end** (default): keeps those frames after the visible callstack so the real call site stays first.

## Options and preferences

The Console section of [Preferences](./Preferences.md) exposes the same options as the in-window Settings menu: **Sync with Unity Console Settings**, **Collapse**, **Show Timestamp**, the callstack mode, **Use Monospace font**, **Log Entry Lines** (1–10), **Log Font Size** (8–24, default 11), **Clear on Play/Build/Recompile**, **Error Pause** and the native Stack Trace Logging submenu.

**Clear on Play**, **Clear on Build**, **Clear on Recompile** and **Error Pause** always read and write Unity's native Console settings. When **Sync with Unity Console Settings** is on, the remaining Console options also follow and edit Unity's native flags and `ConsoleWindowLogLineCount`; when off, the package stores its own values. The callstack strip mode and log font size stay independent of Unity's settings.

Turning off **Rewrite Console Window** in [Preferences](./Preferences.md) restores the native Console window.
