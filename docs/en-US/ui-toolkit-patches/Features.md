# Features

This page lists the views replaced by UI Toolkit Patches and the actions available in each.

## Animator State Machine Inspector

Entry point: select a single `AnimatorStateMachine` (for example a layer or sub-state machine) in the Animator window.

- UI Toolkit behaviours list with foldouts, icons, remembered expanded state and **?**, preset and **⋮** header buttons.
- **Add Behaviour** button using Unity's native behaviour picker.
- UI Toolkit component bodies (`CreateInspectorGUI()` or `IEmbeddedInspector`) and IMGUI fallback inside `IMGUIContainer`.
- Native transition editor shown at the top when present.
- Behaviour context menu actions: Edit Script, Reset, Save changes in PlayMode, Remove, Move Up, Move Down, Copy, Paste Behaviour As New and Paste Behaviour Values.
- Refresh when behaviours change or editors become invalid; automatic fallback to the native inspector on error.

## Prefab Overrides Window

Entry point: open the Overrides menu for a Prefab instance in the Inspector.

- Header with Prefab instance and context, warning help boxes and the unused overrides button.
- Override tree with icons and overlay icons, multiple selection, and preserved expanded and selected rows.
- Revert All, Apply All, Revert Selected and Apply Selected actions.
- Escape closes the popup.
- Clicking one row opens the comparison popup; selecting multiple rows or none hides it.

## Prefab Comparison

Entry point: select a single row in the Prefab Overrides window.

- Prefab Source (read-only) and Override (editable) columns; a single Added or Removed column for added or removed objects.
- Revert and Apply dropdown; Apply uses Unity's `HandleApplyMenuItems` targets.
- UI Toolkit component bodies wrapped in a component foldout, with IMGUI fallback in an `IMGUIContainer`.
- Preserved property context menus (Copy Property Path, Apply to Prefab, Revert, Copy, Paste).
- Vertical scrolling with a visible height cap of 800 points (or less on shorter screens).
- Automatic refresh of the owner Prefab Overrides window when an override is edited.

## Preferences

Entry point: **Edit &gt; Preferences &gt; UI Toolkit Patches** on Windows or **Unity &gt; Preferences &gt; UI Toolkit Patches** on macOS.

- Toggle **Override Animator State Machine Inspector**.
- Toggle **Override Prefab Overrides Window**.
- Language selector for English, Japanese, Simplified Chinese and Traditional Chinese.

See [Preferences](./Preferences.md) for the `EditorPrefs` keys and defaults.
