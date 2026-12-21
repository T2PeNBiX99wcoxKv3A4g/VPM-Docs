# 界面

VRCFury Disabler 在两个入口之间共用同一套界面：

- **Tools &gt; VRCFury Disabler** 打开独立窗口（`VRCFuryDisablerWindow`，菜单优先级 1300，最小尺寸 460 × 360）。由于窗口标签页已经显示本地化标题与图标，视图内的标题栏标题会被隐藏。
- **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS 上为 **Unity &gt; Preferences &gt; VRCFury Disabler**）在 Unity Preferences 中以按用户的 `SettingsProvider` 显示同一视图，搜索关键字为 VRCFury、Disabler、Progress、Window。在 Preferences 中会显示标题栏标题与图标。

两个入口构建同一个视图（`VRCFuryDisablerView.Create`）并保持同步：更改开关会写入 `EditorPrefs`，触发 `VRCFuryDisablerSettings.Changed`，所有打开的视图会通过 `SetValueWithoutNotify` 同步该值。视图在分离时取消订阅，在重新附加时重新同步所有开关。

![VRCFury Disabler window](/vrcfury-disabler/window-overview.png)

## 标题栏与语言选择器

- 在 Preferences 页面中，标题栏显示 VRCFury Disabler 图标（24 px）与标题；两个入口的右侧（`languageSlot`）都有语言选择器。
- 语言选择器来自 `io.github.ykysnk.localization`（`CreateLanguagePicker()`），可在英语（`en-US`）、日语（`ja-JP`）、简体中文（`zh-Hans`）与繁体中文（`zh-Hant`）之间立即切换界面文本。菜单路径 **Tools &gt; VRCFury Disabler** 与 Preferences 路径保持英文。
- 窗口和 Preferences 的标题通过 `label.vrcfury_disabler.window_title` 本地化，并随语言切换更新。

## 顶部免责声明

标题栏下方有一条只读通知，显示本地化的 `label.vrcfury_disabler.intro_notice` 文本：如果使用并开启了 VRCFury Disabler 的任意功能，请不要向 VRCFury 官方维护者反馈问题；反馈前请关闭所有功能；所有功能都可以关闭。它始终可见并随语言本地化。

## 卡片与分组操作

免责声明下方按 `GroupOrder` 排列七张卡片：**进度窗口**（`window`）、**优化**（`optimize`）、**修正**（`fixes`）、**Avatar 结构**（`avatar`）、**控制器与动画**（`controllers`）、**菜单、资源与物理**（`assets`）和 **自动升级与钩子**（`hooks`）。每张卡片的标题栏左侧是本地化分组名，右上角是两个按钮：

- **全选**（`label.vrcfury_disabler.select_all`）：开启该卡片中的所有开关。
- **全不选**（`label.vrcfury_disabler.deselect_all`）：关闭该卡片中的所有开关。

每个按钮对该卡片调用一次 `VRCFuryDisablerSettings.SetMany(groupIds, true/false)`，然后调用一次 `Loader.SyncWithSettings()`，因此整张卡片通过一次设置变更和一次补丁重载完成更新。

![Category header actions](/vrcfury-disabler/group-actions.png)

**自动升级与钩子** 卡片包含 90 个开关：先是 10 个通用开关，然后按 `VRCFuryDisablerSettings.Toggles` 中定义的顺序排列 80 个逐钩子开关，每个都带有红色重新载入提示。

![Hooks card](/vrcfury-disabler/hooks-section.png)

## 开关行

每个开关行显示：

1. 一个复选框及其后的本地化开关名称。复选框绘制在标签之前；其值通过 `SetValueWithoutNotify` 从 `EditorPrefs` 载入，因此构建界面时不会触发变更事件。
2. 复选框和标签下方的三行说明，由 `...:tooltip` 字符串按 `\n` 拆分生成。三行含义始终一致：
   - **默认：** VRCFury 原本的行为。
   - **勾选后：** 开启开关后会发生什么。
   - **影响：** 实际后果或风险；这一行显示为黄色（`vrcf-disabler-toggle-impact`）。
3. 对于 `RequiresReload = true` 的 83 个开关，说明下方还有一行红色提示：“需要重新载入脚本后才会生效。”（`label.vrcfury_disabler.requires_reload`，CSS 类 `vrcf-disabler-toggle-reload`）。重新载入的文字有意不放进三行提示中。

更改复选框会调用 `VRCFuryDisablerSettings.Set(id, value)`，随后调用 `Loader.SyncWithSettings()`。加载器会移除它拥有的所有补丁（`harmony.UnpatchAll(harmony.Id)`），并只重新运行开关已开启的补丁组，因此所有开关关闭时本包拥有 0 个 Harmony 补丁，关闭开关即可恢复 VRCFury 的原本行为。

## 相关页面

- [概述](./Overview.md)
- [安装](./Installation.md)
- [重新载入](./Reloading.md)
