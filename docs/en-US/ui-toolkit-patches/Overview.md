# Overview

UI Toolkit Patches is an editor-only VPM package that replaces selected Unity IMGUI editors with UI Toolkit views while keeping Unity's own data, actions and fallbacks. It also adds optional Project Browser and Console rewrites, UI Toolkit context menus/dialogs and editor memory/performance tools.

It is designed for Unity 2022.3 and works alongside Unity's native editors: the package overrides drawing, while applying, reverting, undo and serialization stay in Unity's hands. If a patch encounters an error, the native IMGUI view is shown instead.

## What is included

| Feature | What it does |
| --- | --- |
| [Animator State Machine Inspector](./Animator-State-Machine-Inspector.md) | Replaces the inspector for `AnimatorStateMachine` targets with a UI Toolkit behaviours list, header actions and context menu. |
| [Prefab Overrides Window](./Prefab-Overrides-Window.md) | Replaces Unity's Prefab Overrides popup with a UI Toolkit override tree and Revert/Apply actions. |
| [Prefab Comparison](./Prefab-Comparison.md) | Replaces the override comparison popup with a scrollable UI Toolkit view that hosts UI Toolkit and IMGUI component editors. |
| [Project Browser](./Project-Browser.md) | Opt-in rewrite of the Project window with folder trees, search, markers, tags, badges, shortcuts, drag-and-drop and saved preferences. |
| [Console Window](./Console-Window.md) | Opt-in rewrite of the Console with search, collapsed duplicates, clickable file paths, callstack modes and a resizable detail panel. |
| [Context Menus & Dialogs](./Context-Menus.md) | Optional UI Toolkit replacements for Unity context popups and blocking `EditorUtility` dialogs. |
| [Preferences](./Preferences.md) | Adds **Preferences &gt; UI Toolkit Patches** for all visual overrides, Project Browser/Console options, search and memory/performance tools, and the language selector. |

See [Features](./Features.md) for a complete list of entry points and actions. Preferences are documented in [Preferences](./Preferences.md).

Most visual overrides are on by default; the Project Browser rewrite, Console rewrite, UI Toolkit context menus and native dialog replacement are opt-in.

## Requirements

- Unity 2022.3 or newer.
- Editor-only: the package adds editor views and patches and does not add runtime components.
- A VPM client such as ALCOM or the VPM CLI is recommended for installation.

## Dependencies

| Package | Why |
| --- | --- |
| `io.github.ykysnk.utils` | Reflection helpers, patch loader base classes, custom dialog and editor helpers used by the patches. |
| `io.github.ykysnk.localization` | Localized menu entries, preference labels and the language selector. |
