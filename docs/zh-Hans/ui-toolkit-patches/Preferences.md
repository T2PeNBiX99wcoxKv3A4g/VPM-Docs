# 首选项

在 Windows 上打开 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 上打开 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

![UI Toolkit Patches 首选项](/ui-toolkit-patches/preferences.png)

## 覆盖开关

| 设置 | 默认值 | 作用 |
| --- | --- | --- |
| 覆盖 Animator 状态机检视器 | 开启 | 显示 [UI Toolkit Animator 状态机检视器](./Animator-State-Machine-Inspector.md)。关闭后使用 Unity 原生检视器。 |
| 覆盖预制体覆盖窗口 | 开启 | 显示 [UI Toolkit 预制体覆盖窗口](./Prefab-Overrides-Window.md) 和 [预制体比较](./Prefab-Comparison.md)。关闭后使用 Unity 原生窗口。 |

每个开关都会在绘制相应编辑器时检查，因此更改后会在该编辑器下次打开或刷新时生效。

## 语言

语言选择器会更改该包菜单项和首选项标签所使用的语言。可用语言包括：

- 英语（`en-US`）
- 日语（`ja-JP`）
- 简体中文（`zh-CN`）
- 繁体中文（`zh-TW`）

选择结果会和开关值一起按用户存储在 `EditorPrefs` 中：

| 键 | 类型 | 默认值 |
| --- | --- | --- |
| `io.github.ykysnk.ui-toolkit-patches.override-state-machine-inspector` | bool | `true` |
| `io.github.ykysnk.ui-toolkit-patches.override-prefab-overrides-window` | bool | `true` |

所选语言由 `io.github.ykysnk.localization` 存储在该包的本地化 id 下。
