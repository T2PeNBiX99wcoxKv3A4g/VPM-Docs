# Overview

UI Toolkit Patches is an editor-only VPM package that replaces selected Unity IMGUI editors with UI Toolkit views while keeping Unity's own data, actions and fallbacks.

It is designed for Unity 2022.3 and works alongside Unity's native editors: the package overrides the drawing only, so applying, reverting, undo and serialization stay in Unity's hands. If a patch encounters an error, the native IMGUI view is shown instead.

## What is included

| Feature | What it does |
| --- | --- |
| [Animator State Machine Inspector](./Animator-State-Machine-Inspector.md) | Replaces the inspector for `AnimatorStateMachine` targets with a UI Toolkit behaviours list, header actions and context menu. |
| [Prefab Overrides Window](./Prefab-Overrides-Window.md) | Replaces Unity's Prefab Overrides popup with a UI Toolkit override tree and Revert/Apply actions. |
| [Prefab Comparison](./Prefab-Comparison.md) | Replaces the override comparison popup with a scrollable UI Toolkit view that hosts UI Toolkit and IMGUI component editors. |
| [Preferences](./Preferences.md) | Adds **Preferences &gt; UI Toolkit Patches** to disable each override and choose the UI language. |

See [Features](./Features.md) for a complete list of entry points, actions and `EditorPrefs` keys.

## Requirements

- Unity 2022.3 or newer.
- Editor-only: the package adds editor views and patches and does not add runtime components.
- A VPM client such as ALCOM or the VPM CLI is recommended for installation.

## Dependencies

| Package | Why |
| --- | --- |
| `io.github.ykysnk.utils` | Reflection helpers, patch loader base classes and editor helpers used by the patches. |
| `io.github.ykysnk.localization` | Localized menu entries, preference labels and the language selector. |
