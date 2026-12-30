# 概览

UI Toolkit Patches 是仅限编辑器的 VPM 包，使用 UI Toolkit 视图替换选定的 Unity IMGUI 编辑器，同时保留 Unity 自身的数据、操作与回退机制。它还增加了可选的 Project 浏览器与 Console 重写、UI Toolkit 上下文菜单／对话框，以及编辑器内存与性能工具。

设计用于 Unity 2022.3，可与 Unity 原生编辑器共存：包只覆写绘制，因此应用、还原、撤销与序列化仍由 Unity 处理。若补丁遇到错误，会改为显示原生 IMGUI 视图。

## 包含内容

| 功能 | 作用 |
| --- | --- |
| [Animator 状态机检查器](./Animator-State-Machine-Inspector.md) | 使用 UI Toolkit 行为列表、标题栏操作与上下文菜单替换 `AnimatorStateMachine` 目标的检查器。 |
| [Prefab 覆盖窗口](./Prefab-Overrides-Window.md) | 使用 UI Toolkit 覆盖树与 Revert／Apply 操作替换 Unity 的 Prefab Overrides 弹出窗口。 |
| [Prefab 比较](./Prefab-Comparison.md) | 使用可滚动的 UI Toolkit 视图替换覆盖比较弹出窗口，并承载 UI Toolkit 与 IMGUI 组件编辑器。 |
| [Project 浏览器](./Project-Browser.md) | 可选重写 Project 窗口，提供文件夹树、搜索、标记、标签、徽章、快捷键、拖放与保存的首选项。 |
| [Console 窗口](./Console-Window.md) | 可选重写 Console，提供搜索、合并重复日志、可点击文件路径、堆栈模式与可调整大小的详情面板。 |
| [上下文菜单与对话框](./Context-Menus.md) | 可选用 UI Toolkit 替换 Unity 上下文弹出菜单与阻塞式 `EditorUtility` 对话框。 |
| [首选项](./Preferences.md) | 添加 **Preferences &gt; UI Toolkit Patches**，包含所有界面覆盖、Project 浏览器／Console 选项、搜索与内存／性能工具，以及语言选择器。 |

完整的入口与操作列表请参见[功能列表](./Features.md)；首选项请参见[首选项](./Preferences.md)。

大多数界面覆盖默认开启；Project 浏览器重写、Console 重写、UI Toolkit 上下文菜单与原生对话框替换为可选开启。

## 需求

- Unity 2022.3 或更新版本。
- 仅限编辑器：包增加编辑器视图与补丁，不添加运行时组件。
- 建议使用 ALCOM 或 VPM CLI 等 VPM 客户端安装。

## 依赖

| 包 | 原因 |
| --- | --- |
| `io.github.ykysnk.utils` | 补丁使用的反射辅助、补丁加载器基类、自定义对话框与编辑器辅助。 |
| `io.github.ykysnk.localization` | 本地化菜单项、首选项标签与语言选择器。 |
