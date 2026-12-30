# Preferences

Open **Edit &gt; Preferences &gt; UI Toolkit Patches** on Windows or **Unity &gt; Preferences &gt; UI Toolkit Patches** on macOS.

![UI Toolkit Patches preferences](/ui-toolkit-patches/preferences.png)

The page is grouped into **Visual Overrides**, **Project Browser**, **Console**, **Project & Search Tools**, **Memory & Auto Cleanup** and **Editor Performance**. The language picker in the header switches the package UI between English, Japanese, Simplified Chinese and Traditional Chinese.

## Visual Overrides

| Setting | Default | Effect |
| --- | --- | --- |
| Override Animator State Machine Inspector | On | Shows the [UI Toolkit Animator State Machine Inspector](./Animator-State-Machine-Inspector.md). Turn off to use Unity's native inspector. |
| Override Prefab Overrides Window | On | Shows the [UI Toolkit Prefab Overrides Window](./Prefab-Overrides-Window.md) and [Prefab Comparison](./Prefab-Comparison.md). Turn off to use Unity's native windows. |
| Override Native Unity Dialogs | Off | Shows the blocking UI Toolkit dialog for `EditorUtility.DisplayDialog` and `DisplayDialogComplex`. See [Context Menus & Dialogs](./Context-Menus.md). |
| Use UI Toolkit Context Menus | Off | Replaces Unity `GenericMenu` and menu-path/custom context popups with UI Toolkit menus. Native object context menus and main menu bar dropdowns are not affected. See [Context Menus & Dialogs](./Context-Menus.md). |

Each toggle is checked when the corresponding editor is drawn, so changing it takes effect the next time that editor opens or refreshes.

## Project Browser

![Project Browser preferences](/ui-toolkit-patches/preferences-project-browser.png)

These options apply to the [Project Browser](./Project-Browser.md) rewrite.

| Setting | Default | Effect |
| --- | --- | --- |
| Rewrite Project Browser (Trial) | Off | Replaces the Project window's IMGUI content with the UI Toolkit view while keeping the native window host, toolbar extensions and project callbacks. |
| Show File Suffix in Project Browser | On | Appends the extension (`.cs`, `.prefab`, `.asset`, etc.) to asset names. |
| Alternating Row Backgrounds | On | Alternates row shading in the folder tree and asset list/grid. |
| Folder & Subasset Hierarchy Lines | On | Draws tree guide lines connecting folders and subassets. |
| Folder Content Overlay | On | Overlays a small icon of the dominant file type on folder icons. |
| Custom Icon Overlays | On | With lilEditorToolbox installed, draws per-asset overlay textures from its Icon Overlay data. |
| Asset Marker Colors | On | Uses Asset Marker colors to tint list rows and grid icons. |
| Unitypackage Import Highlight | On | With lilEditorToolbox installed, highlights assets imported from its selected Unitypackage, including folder edge markers. |
| Prefab Info Badges | On | Shows prefab type badges after prefab names (Regular, Variant, Variant: parent). |
| Material Variant Badge | On | Shows the parent material name as a Variant badge on material variants. |
| Material Render Queue Badge | On | Shows each material's render queue value (`Q: ...`). |
| Material Shader Badge | On | Shows each material's shader name, or `ERROR MATERIAL` when unsupported. |

The Project Browser appearance options all default to on; only the rewrite itself defaults to off.

## Console

![Console preferences](/ui-toolkit-patches/preferences-console.png)

The top toggle controls the [Console Window](./Console-Window.md) rewrite; the remaining rows configure its entries and toolbar state.

| Setting | Default | Effect |
| --- | --- | --- |
| Rewrite Console Window | Off | Replaces the native Console window content with the UI Toolkit view. |
| Sync with Unity Console Settings | Off | Makes the Console options below read from and write Unity's native Console flags and `ConsoleWindowLogLineCount`; off keeps package-local values. |
| Collapse | On | Merges duplicate logs into one block with a count bubble. |
| Show Timestamp | On | Shows the latest occurrence time on each log block. |
| Strip logging callstack | Move hidden frames to end | None leaves stacks intact; Strip removes `HideInCallstack` / `StackTraceHidden` frames; Move hidden frames to end keeps them at the end so the real call site is first. |
| Use Monospace font | Off | Uses a monospace font for Console entries and detail text. |
| Log Entry Lines | 4 | Maximum lines shown per log block, 1–10. |
| Log Font Size | 11 | Font size for Console log entries and detail text, 8–24. |
| Clear on Play / Clear on Build / Clear on Recompile | Unity setting | Always read and write Unity's native Console flags. |
| Error Pause | Unity setting | Always read and write Unity's native Error Pause setting. |

The rows below **Sync with Unity Console Settings** are disabled in the Preferences UI while sync is on; the values follow Unity's native settings. The callstack strip mode and **Log Font Size** are always stored by this package.

## Project & Search Tools

![Project and Search Tools preferences](/ui-toolkit-patches/preferences-project-tools.png)

All four options are off by default.

| Setting | Effect |
| --- | --- |
| Speed Up Advanced Object Picker | Removes the unindexed Asset Database (`All`) provider from Unity's advanced object picker. Only indexed Project and Hierarchy providers remain; built-in Unity resources are no longer listed. |
| Fix Asset Previewer Repaint Loop | Stops the hover preview from forcing an IMGUI Project window repaint on every editor update; the preview still follows the mouse and hides on leave. |
| Speed Up Unity Search Index | Excludes serialized object properties from Unity's default Search index (`p:` property queries stop matching). File, type, label and folder searches keep working; toggling rebuilds the index in the background. |
| Fix Unity Search Folder Error | Fixes `IndexOutOfRangeException` when a filter-only query scores a folder path with an empty file name (such as a path ending in `/`), preventing `Failed to get fetch Project provider items` and missing results. |

## Memory & Auto Cleanup

![Memory and Auto Cleanup preferences](/ui-toolkit-patches/preferences-memory.png)

| Setting | Default | Effect |
| --- | --- | --- |
| Auto Unload Unused Assets | Off | Periodically calls `EditorUtility.UnloadUnusedAssetsImmediate(true)` while the editor is idle; skipped while compiling, importing, playing or building. |
| Cleanup Interval (Seconds) | 120 | Interval between automatic cleanups, 15–3600. When a cleanup frees less than 16 MB, the interval backs off up to 4x (capped at 3600 seconds); manual cleanup or freeing enough memory resets it. |
| Memory Pressure Threshold (MB) | 2048 | Runs an extra cleanup when allocated memory is above this many MB and has grown by at least 256 MB since the last cleanup (checked every 5 seconds, at most once every 30 seconds). |
| Trim Working Set After Cleanup (Windows) | Off | Calls `SetProcessWorkingSetSize(-1, -1)` after cleanup to page out unused working-set pages; lowers reported memory but pages may reload from disk later. |
| Clean Up Editor Memory Now | — | Runs unused-asset unload and garbage collection immediately. The same action is available under **Tools &gt; UI Toolkit Patches &gt; Clean Up Editor Memory**. |

## Editor Performance

![Editor Performance preferences](/ui-toolkit-patches/preferences-performance.png)

All options in this section are off by default.

| Setting | Default / range | Effect |
| --- | --- | --- |
| Throttle Modular Avatar Armature Lock | Off | Runs Modular Avatar's armature-lock update at 30 Hz instead of every editor tick; locked preview transforms may lag up to 33 ms. |
| Throttle NDMF Property Monitor | Off | Runs NDMF `PropertyMonitor.CheckAllObjects` at 30 Hz; property changes may lag up to 33 ms. |
| Limit Editor Update Rate | Off | Caps `EditorApplication.update` while editing, preventing heavy throttled callbacks from overdriving other per-frame work. Skipped while compiling, importing, playing or building. |
| Editor Update Rate Limit (Hz) | 120, 15–240 | Maximum editor update ticks per second while the limiter is enabled. |
| Increase Asset Import Workers | Off | Sets this project's desired asset import worker count above Unity's default; restores the previous value when turned off. |
| Asset Import Worker Count | 8, 1–CPU count | Number of parallel asset import workers for this project. |
| Optimize lilEditorToolbox Hierarchy Polygon Counter | Off | Uses a per-frame cached subtree count instead of repeated `GetComponentsInChildren` and `mesh.triangles` allocations on each Hierarchy repaint; keeps the same polygon counts and label. |
| Optimize Mochie Shader Upgrader | Off | When Mochie's Unity Shaders is installed, prefilters material files by shader GUID, variant parent and version stamp and replaces blocking scan/upgrade progress bars with Unity's background Progress API and cancellation. |

## Stored preferences

All package preferences are stored per user in `EditorPrefs` and are not committed. They use the prefix `io.github.ykysnk.ui-toolkit-patches.`.

| Key suffix | Type | Default |
| --- | --- | --- |
| `override-state-machine-inspector` | bool | `true` |
| `override-prefab-overrides-window` | bool | `true` |
| `override-native-dialogs` | bool | `false` |
| `use-ui-toolkit-context-menus` | bool | `false` |
| `rewrite-project-browser` | bool | `false` |
| `project-browser-show-suffix` | bool | `true` |
| `project-browser-alternating-background` | bool | `true` |
| `project-browser-hierarchy-lines` | bool | `true` |
| `project-browser-folder-content-overlay` | bool | `true` |
| `project-browser-icon-overlay` | bool | `true` |
| `project-browser-asset-marker` | bool | `true` |
| `project-browser-unitypackage-highlight` | bool | `true` |
| `project-browser-prefab-info` | bool | `true` |
| `project-browser-material-variant` | bool | `true` |
| `project-browser-material-queue` | bool | `true` |
| `project-browser-material-shader` | bool | `true` |
| `rewrite-console` | bool | `false` |
| `console.sync-with-unity` | bool | `false` |
| `console.collapse` | bool | `true` |
| `console.show-timestamp` | bool | `true` |
| `console.callstack-mode` | int | `2` (Move hidden frames to end) |
| `console.monospace` | bool | `false` |
| `console.max-lines` | int | `4` |
| `console.log-font-size` | int | `11` |
| `speed-up-advanced-object-picker` | bool | `false` |
| `fix-asset-previewer-repaint-loop` | bool | `false` |
| `speed-up-unity-search` | bool | `false` |
| `fix-unity-search-folder-score` | bool | `false` |
| `auto-cleanup-unused-assets` | bool | `false` |
| `auto-cleanup-interval-seconds` | int | `120` |
| `auto-cleanup-memory-threshold-mb` | int | `2048` |
| `trim-working-set-after-cleanup` | bool | `false` |
| `limit-editor-update-rate` | bool | `false` |
| `editor-update-rate-limit-hz` | int | `120` |
| `throttle-modular-avatar-armature-lock` | bool | `false` |
| `throttle-ndmf-property-monitor` | bool | `false` |
| `increase-asset-import-workers` | bool | `false` |
| `asset-import-worker-count` | int | `8` |
| `optimize-lil-editor-toolbox-polygon-counter` | bool | `false` |
| `optimize-mochie-shader-upgrader` | bool | `false` |

The selected UI language is stored by `io.github.ykysnk.localization` under the package's localization id.
