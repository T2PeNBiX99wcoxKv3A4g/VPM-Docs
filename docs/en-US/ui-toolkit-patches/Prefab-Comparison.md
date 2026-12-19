# Prefab Comparison

Selecting a single override in the [Prefab Overrides Window](./Prefab-Overrides-Window.md) opens the comparison popup. It shows the Prefab source and the override side by side using UI Toolkit, and keeps Unity's native property editors, context menus and apply targets.

![Prefab comparison popup](/ui-toolkit-patches/prefab-comparison.png)

## Header and actions

- The left column is **Prefab Source** and is read-only; the right column is **Override** and can be edited.
- For an added or removed object, a single **Added** or **Removed** column is shown instead.
- **Revert** reverts the current override and closes the popup.
- **Apply** opens a UI Toolkit dropdown menu with the same apply targets as Unity's native menu; **Apply** is disabled when the override cannot be applied.
- **No Overrides** is shown when the selected modification no longer exists.

## Component editors

Each side chooses its component view automatically:

- Editors that provide a UI Toolkit inspector (`CreateInspectorGUI()` or the package's `IEmbeddedInspector`) are rendered with UI Toolkit in a foldout with the component icon and title.
- GameObjects and IMGUI-only editors, including `GenericInspector`, are hosted in an `IMGUIContainer` with Unity's comparison mode and disabled state set.

![IMGUI component comparison](/ui-toolkit-patches/prefab-comparison-imgui.png)

Both paths keep Unity's native property context menus, such as **Copy Property Path**, **Apply to Prefab**, **Revert**, **Copy** and **Paste**, and edits on the Override side mark the owner window for refresh.

## Height and scrolling

The popup height follows the measured content height, capped at `min(contentHeight, clamp(screenHeight - 160, 240, 800))` points. Content taller than the visible popup is placed in a vertical `ScrollView`, so long component inspectors stay usable and the header remains visible. The body waits for IMGUI editors to finish measuring before resizing the popup, which avoids flashing a tall panel when the popup opens.

## Fallback

If the comparison view cannot be built, Unity's native comparison popup is shown. Turning off **Override Prefab Overrides Window** in [Preferences](./Preferences.md) restores the native window and comparison popup.
