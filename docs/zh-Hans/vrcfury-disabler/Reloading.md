# 重新载入

139 个开关中有 83 个标记为 `RequiresReload = true`：**自动升级与钩子** 卡片中的 80 个逐钩子开关，以及 `sane_unity_settings`、`playmode_settings` 和 `keep_editoronly_longer`。其余 56 个开关在补丁加载器重新同步后立即生效，不会显示红色提示或触发横幅。

![Reload banner](/vrcfury-disabler/reload-banner.png)

## 为什么这些开关需要重新载入

80 个逐钩子开关控制 VRCFury 自行安装的钩子。其中 78 个由 `VFInitFilterPatch` 修补 `VF.Hooks.VFInitHook.IsValid`，使其对所选钩子类返回 `false`。VRCFury 在脚本载入时初始化钩子并调用 `IsValid`，因此这一判断只会在重新载入脚本时被读取。其余两个逐钩子开关直接修补 `AudioLinkPlayModeRefreshHook.Process` 和 `FixParallelImportSettingsHook.Init`，但界面仍将它们标记为 `RequiresReload`，因为钩子是在载入时初始化的。三个启动开关（`sane_unity_settings`、`playmode_settings`、`keep_editoronly_longer`）修补的是在编辑器启动或脚本载入时运行的 VRCFury 钩子，因此同样需要重新载入。

其余开关修补的是每次执行时都会查找的 VRCFury 构建步骤、服务或编辑器方法；共享的 `Loader` 会在设置变更时立即重新应用补丁，因此无需重新载入脚本即可生效。

## 待重新载入的检测

`VRCFuryDisablerSettings` 为需要重新载入的开关保留域加载时的基准值：

1. 首次访问设置时（或首次调用 `Set` / `SetMany` 时），`EnsureReloadBaseline()` 将所有 `RequiresReload = true` 开关当前的 `EditorPrefs` 值记录到 `_reloadBaseline`，并将 `_hasPendingReload` 设为 `false`。
2. 每次 `Set` 或 `SetMany` 都会写入 `EditorPrefs`、触发 `Changed`，并调用 `UpdatePendingReload()`。`UpdatePendingReload()` 将每个需要重新载入开关的当前 `EditorPrefs` 值与基准值比较。只要有一个不同，`_hasPendingReload` 就变为 `true` 并触发 `PendingReloadChanged`；如果全部恢复一致，则变为 `false` 并再次触发事件。
3. `HasPendingReload` 在读取时也会按需执行同样的比较，因此即使事件尚未到达也始终是最新状态。

## 重新载入横幅

当 `HasPendingReload` 为 true 时，窗口和 Preferences 页面的顶部免责声明下方都会出现红色横幅（`reloadBar`，带红色调背景与边框），其中包含：

- 本地化消息 `label.vrcfury_disabler.reload_pending`（“有需要重新载入脚本才能应用的变更。”）。
- 调用 `EditorUtility.RequestScriptReload()` 的 **重新载入脚本** 按钮（`label.vrcfury_disabler.reload_scripts`）。

两个视图都订阅 `PendingReloadChanged`，并在附加、分离和设置变更时刷新横幅（`DisplayStyle.Flex` 或 `DisplayStyle.None`），因此两个入口中的横幅会同时出现和消失。

## 不重新载入就清除横幅

由于待重载状态是与域加载时基准值的比较，将需要重新载入的开关切回脚本最后一次载入时的值即可立即清除横幅。例如，开启某个钩子开关后在重新载入之前又将其关闭，值会与基准值一致，不需要重新载入。只要还有其他需要重新载入的开关与基准值不同，切换另一个开关不会清除横幅。

## 通过重新载入清除横幅

手动重新载入脚本（**重新载入脚本** 按钮，或任何导致域重新加载的脚本修改或操作）会重建静态状态：下次访问设置时会从当前 `EditorPrefs` 值捕获新的基准值，`_hasPendingReload` 从 `false` 开始，VRCFury 的钩子初始化会使用新的开关值运行。之后横幅会保持隐藏，直到再次更改需要重新载入的开关。

## 相关页面

- [概述](./Overview.md)
- [安装](./Installation.md)
- [界面](./Interface.md)
