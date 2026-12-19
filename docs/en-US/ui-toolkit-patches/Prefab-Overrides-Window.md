# Prefab Overrides Window

The Prefab Overrides popup is drawn with UI Toolkit while the override tree, selection and actions remain owned by Unity's Prefab Overrides window.

![Prefab Overrides window](/ui-toolkit-patches/prefab-overrides-window.png)

## Header

The header shows the overrides title, the Prefab instance the overrides belong to, and the scene or prefab context. When applying is not possible for the instance, the title changes to **Review or Revert Overrides** and the Apply button is disabled.

## Override tree

The tree lists the selected Prefab instance, its changed objects and components, and nested overrides:

- Icons and overlay icons identify objects, removed and added components.
- Selecting a single override row opens the [Prefab Comparison](./Prefab-Comparison.md) popup next to the row.
- Selecting multiple rows switches the action buttons to **Revert Selected** and **Apply Selected**.
- Collapsed nodes and selection are restored when the window refreshes after an action.

## Actions and states

- **Revert All** reverts every override on the instance; **Apply All** applies applicable overrides to the source Prefab.
- **Revert Selected** and **Apply Selected** operate on the selected overrides.
- **Unused overrides** opens Unity's unused overrides popup; removing unused overrides refreshes the tree.
- When there is nothing to show, the window displays **No overrides**, a message for multiple selected Prefabs, or Unity's warning help boxes for invalid scripts, missing SerializeReference types, model Prefabs and immutable Prefabs.
- Press **Escape** while the popup is focused to close it.

## Fallback

If an exception occurs while building the view, the native IMGUI Prefab Overrides window is used. Turning off **Override Prefab Overrides Window** in [Preferences](./Preferences.md) restores both this window and the comparison popup to Unity's native implementation.
