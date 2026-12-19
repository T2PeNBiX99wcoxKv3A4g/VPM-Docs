# 概览

UI Toolkit Patches 是一个仅限编辑器的 VPM 包，它用 UI Toolkit 视图替换选定的 Unity IMGUI 编辑器，同时保留 Unity 自身的数据、操作与回退机制。

它面向 Unity 2022.3 设计，可与 Unity 原生编辑器并存：该包只覆盖绘制部分，因此应用、还原、撤销和序列化仍由 Unity 负责。如果补丁遇到错误，则会改为显示原生 IMGUI 视图。

## 包含的内容

| 功能 | 作用 |
| --- | --- |
| [Animator 状态机检视器](./Animator-State-Machine-Inspector.md) | 用 UI Toolkit 行为列表、标题操作和右键菜单替换 `AnimatorStateMachine` 目标的检视器。 |
| [预制体覆盖窗口](./Prefab-Overrides-Window.md) | 用 UI Toolkit 覆盖树与还原/应用操作替换 Unity 的预制体覆盖弹出窗口。 |
| [预制体比较](./Prefab-Comparison.md) | 用可滚动的 UI Toolkit 视图替换覆盖比较弹出窗口，其中承载 UI Toolkit 与 IMGUI 组件编辑器。 |
| [首选项](./Preferences.md) | 添加 **Preferences &gt; UI Toolkit Patches**，用于禁用各项覆盖并选择 UI 语言。 |

完整的入口、操作与 `EditorPrefs` 键列表请参见[功能列表](./Features.md)。

## 要求

- Unity 2022.3 或更高版本。
- 仅限编辑器：该包添加编辑器视图和补丁，不添加运行时组件。
- 推荐使用 ALCOM 或 VPM CLI 等 VPM 客户端进行安装。

## 依赖

| 包 | 原因 |
| --- | --- |
| `io.github.ykysnk.utils` | 补丁使用的反射辅助方法、补丁加载器基类和编辑器辅助工具。 |
| `io.github.ykysnk.localization` | 本地化的菜单项、首选项标签和语言选择器。 |
