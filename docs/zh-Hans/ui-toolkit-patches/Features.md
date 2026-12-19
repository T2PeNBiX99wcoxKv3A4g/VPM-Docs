# 功能列表

本页列出 UI Toolkit Patches 替换的视图以及各视图中可用的操作。

## Animator 状态机检视器

入口：在 Animator 窗口中选中单个 `AnimatorStateMachine`（例如层或子状态机）。

- UI Toolkit 行为列表，包含折叠区、图标、记住的展开状态，以及 **?**、预设和 **⋮** 标题按钮。
- **Add Behaviour** 按钮，使用 Unity 原生的行为选择器。
- UI Toolkit 组件主体（`CreateInspectorGUI()` 或 `IEmbeddedInspector`），以及在 `IMGUIContainer` 内的 IMGUI 回退。
- 存在原生过渡编辑器时，它会显示在顶部。
- 行为右键菜单操作：编辑脚本、重置、保存播放模式中的更改、移除、向上移动、向下移动、复制、粘贴为新的行为以及粘贴行为值。
- 行为发生变化或编辑器失效时刷新；出错时自动回退到原生检视器。

## 预制体覆盖窗口

入口：在检视器中打开某个预制体实例的 Overrides 菜单。

- 包含预制体实例与上下文的标题栏、警告帮助框，以及未使用覆盖项按钮。
- 带图标和叠加图标的覆盖树、多选，以及保留展开和选中状态的行。
- Revert All、Apply All、Revert Selected 和 Apply Selected 操作。
- 按 Escape 关闭弹出窗口。
- 单击一行会打开比较弹出窗口；选中多行或未选中任何行时则会隐藏它。

## 预制体比较

入口：在预制体覆盖窗口中选中单行。

- Prefab Source（只读）和 Override（可编辑）列；对于已添加或已移除的对象，则显示单一的 Added 或 Removed 列。
- Revert 和 Apply 下拉菜单；Apply 使用 Unity 的 `HandleApplyMenuItems` 目标。
- 包装在组件折叠区中的 UI Toolkit 组件主体，以及在 `IMGUIContainer` 中的 IMGUI 回退。
- 保留的属性右键菜单（Copy Property Path、Apply to Prefab、Revert、Copy、Paste）。
- 垂直滚动，可见高度上限为 800 点（屏幕较矮时更小）。
- 编辑覆盖时自动刷新所属的预制体覆盖窗口。

## 首选项

入口：Windows 上的 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或 macOS 上的 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

- 切换 **覆盖 Animator 状态机检视器**。
- 切换 **覆盖预制体覆盖窗口**。
- 英语、日语、简体中文和繁体中文的语言选择器。

参见[首选项](./Preferences.md)了解 `EditorPrefs` 键和默认值。
