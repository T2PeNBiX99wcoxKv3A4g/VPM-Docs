# Context Menus & Dialogs

Two optional Preferences toggles replace more of Unity's native UI with UI Toolkit: **Use UI Toolkit Context Menus** and **Override Native Unity Dialogs**. Both are off by default.

![UI Toolkit context menu with sections, a submenu and a disabled item](/ui-toolkit-patches/context-menu.png)

## UI Toolkit context menus

Turning on **Use UI Toolkit Context Menus** replaces Unity `GenericMenu` popups, menu-path context popups and custom `DisplayCustomMenu` popups with UI Toolkit menu windows.

- Submenus open in their own popup window so no empty background is left behind.
- Menu items keep their icons, check marks, enabled/disabled states, shortcuts and separators.
- Separators follow the menu item priority groups automatically, matching Unity's native menu grouping.
- Hovering a submenu parent opens the child menu; moving the pointer away closes it. `Escape` or clicking outside dismisses the menu chain with a short close transition.
- The popup opens with a USS fade/slide-in transition.

Native object context menus and the Unity main menu bar dropdowns are not affected; they stay in Unity's native UI.

## Native Unity dialogs

Turning on **Override Native Unity Dialogs** replaces `EditorUtility.DisplayDialog` and `EditorUtility.DisplayDialogComplex` with a blocking custom UI Toolkit dialog. The dialog shows the title, message and the same primary, secondary and cancel buttons and returns the same result as the native call (`true`/`false` or the complex choice index).

When the option is off, or when the replacement cannot be created, Unity's native dialogs are shown instead.

See [Preferences](./Preferences.md) for both toggles and their stored `EditorPrefs` keys.
