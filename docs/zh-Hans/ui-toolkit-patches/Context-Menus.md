# 上下文菜单与对话框

首选项中有两个可选开关可进一步使用 UI Toolkit 替换 Unity 原生界面：**Use UI Toolkit Context Menus** 与 **Override Native Unity Dialogs**。两者默认均关闭。

![包含分区、子菜单与禁用项的 UI Toolkit 上下文菜单](/ui-toolkit-patches/context-menu.png)

## UI Toolkit 上下文菜单

开启 **Use UI Toolkit Context Menus** 后，Unity `GenericMenu` 弹出菜单、菜单路径上下文弹出菜单和自定义 `DisplayCustomMenu` 弹出菜单会替换为 UI Toolkit 菜单窗口。

- 子菜单在各自弹出窗口中打开，不会留下空白背景。
- 菜单项保留图标、勾选状态、启用／禁用状态、快捷键与分隔线。
- 分隔线会根据菜单项优先级分组自动添加，对应 Unity 原生菜单分组。
- 悬停在子菜单父项上会打开子菜单，移开指针则关闭。按 `Escape` 或点击外部会以短暂关闭动画关闭整条菜单链。
- 弹出窗口使用 USS 淡入／滑入动画打开。

原生对象上下文菜单与 Unity 主菜单栏下拉菜单不受影响，仍使用 Unity 原生界面。

## Unity 原生对话框

开启 **Override Native Unity Dialogs** 后，`EditorUtility.DisplayDialog` 与 `EditorUtility.DisplayDialogComplex` 会替换为阻塞式自定义 UI Toolkit 对话框。对话框显示标题、消息以及相同的主按钮、次按钮与取消按钮，并返回与原生调用相同的结果（`true`／`false` 或复杂对话框的选项索引）。

关闭该选项或无法创建替代对话框时，会显示 Unity 原生对话框。

两个开关及其保存的 `EditorPrefs` 键请参见[首选项](./Preferences.md)。
