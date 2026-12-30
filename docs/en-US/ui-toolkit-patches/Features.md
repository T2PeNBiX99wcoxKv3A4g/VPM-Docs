# Features

This page lists the main views replaced by UI Toolkit Patches and the actions available in each. See the linked pages for details, options and screenshots.

## Animator State Machine Inspector

Entry point: select a single `AnimatorStateMachine` (for example a layer or sub-state machine) in the Animator window. See [Animator State Machine Inspector](./Animator-State-Machine-Inspector.md).

- UI Toolkit behaviours list with foldouts, icons, remembered expanded state and **?**, preset and **⋮** header buttons.
- **Add Behaviour** button using Unity's native behaviour picker.
- UI Toolkit component bodies (`CreateInspectorGUI()` or `IEmbeddedInspector`) and IMGUI fallback inside `IMGUIContainer`.
- Native transition editor shown at the top when present.
- Behaviour context menu actions: Edit Script, Reset, Save changes in PlayMode, Remove, Move Up, Move Down, Copy, Paste Behaviour As New and Paste Behaviour Values.
- Refresh when behaviours change or editors become invalid; automatic fallback to the native inspector on error.

## Prefab Overrides Window and Prefab Comparison

Entry points: open the Overrides menu for a Prefab instance, then select a row for comparison. See [Prefab Overrides Window](./Prefab-Overrides-Window.md) and [Prefab Comparison](./Prefab-Comparison.md).

- Header with Prefab instance and context, warning boxes and the unused overrides button.
- Override tree with icons, multiple selection and preserved expanded/selected rows.
- Revert All, Apply All, Revert Selected and Apply Selected.
- Comparison popup with Prefab Source and Override columns, Revert and Apply dropdown, UI Toolkit or IMGUI component bodies and preserved property context menus.
- Escape closes the popup; clicking one row opens comparison, multiple or no selection hides it.

## Project Browser

Entry point: enable **Rewrite Project Browser (Trial)** in [Preferences](./Preferences.md). See [Project Browser](./Project-Browser.md).

- Folder tree with Favorites, Tags, Assets and Packages, plus breadcrumb navigation.
- Search scopes, type/label/log filters, saved searches and hidden package toggle.
- List/tree and grid views with independent icon sizes, subassets, async previews and **Ctrl + mouse wheel** zoom.
- Asset markers, project tags, folder content overlays, custom icon overlays, prefab/material badges, hierarchy lines and unitypackage highlights.
- Inline rename, create menu, drag-and-drop move/copy/import, native context menu, keyboard shortcuts and extension callbacks.

## Console Window

Entry point: enable **Rewrite Console Window** in [Preferences](./Preferences.md). See [Console Window](./Console-Window.md).

- Toolbar with Clear dropdown, Collapse, Error Pause, editor/player dropdown, Settings menu, search and severity counters.
- Log list with severity icons, collapsed duplicate count bubbles, timestamps, configurable line limit and chronological ordering by latest occurrence.
- Resizable detail panel with Copy Log, Open Source, wrapping, copyable text and clickable file links.
- Context menus, keyboard selection/shortcuts, callstack strip modes (None, Strip, Move hidden frames to end) and font size setting.

## Context Menus & Dialogs

Entry points: enable **Use UI Toolkit Context Menus** or **Override Native Unity Dialogs** in [Preferences](./Preferences.md). See [Context Menus & Dialogs](./Context-Menus.md).

- UI Toolkit replacement for `GenericMenu`, menu-path popups and custom menus, with submenus, separators, shortcuts, check/disabled states and open/close transitions.
- UI Toolkit blocking replacement for `EditorUtility.DisplayDialog` and `DisplayDialogComplex`.
- Native object context menus and the main menu bar are not replaced.

## Preferences and editor tools

Entry point: **Edit &gt; Preferences &gt; UI Toolkit Patches** on Windows or **Unity &gt; Preferences &gt; UI Toolkit Patches** on macOS. See [Preferences](./Preferences.md).

- Visual override toggles for Animator, Prefab Overrides, native dialogs and context menus.
- Project Browser and Console sections for their rewrites and options.
- Project & Search Tools: faster object picker, asset previewer repaint fix, Unity Search index and folder-score fixes.
- Memory & Auto Cleanup: automatic and manual unused-asset cleanup, cleanup interval, memory-pressure threshold and Windows working-set trim.
- Editor Performance: Modular Avatar armature-lock and NDMF property-monitor throttles, editor update-rate limit, asset import worker count, lilEditorToolbox polygon counter and Mochie Shader Upgrader optimizations.
