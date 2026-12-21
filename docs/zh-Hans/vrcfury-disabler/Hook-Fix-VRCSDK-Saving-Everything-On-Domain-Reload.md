# 禁用 Stop SDK SaveAssets on domain reload

**禁用 Stop SDK SaveAssets on domain reload** 是 VRCFury Disabler **自动升级与钩子** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

移除 SDK 在脚本重载时设置音频参数中的 SaveAssets 调用。

## 开启开关后的行为

重新载入脚本时不会初始化这个 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用于 `VF.Hooks.VFInitHook.IsValid`。此开关开启时，前缀会对钩子类 `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook` 返回 `false`，因此下次载入脚本时 VRCFury 不会初始化该钩子。由于钩子初始化发生在脚本载入时，此开关标记为需要重新载入脚本。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

VRCFury Avatar 可能重新遇到此补丁原本修正的 SDK Avatar 问题。

## 适用场景

这是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片所做的拆分。每个逐钩子开关默认关闭，显示红色重新载入提示，并在重新载入脚本后生效。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `hook_fix_vrcsdk_saving_everything_on_domain_reload` / `io.github.ykysnk.vrcfury-disabler.hook_fix_vrcsdk_saving_everything_on_domain_reload` |
| UI 卡片 | 自动升级与钩子 (`hooks`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 需要 |
| 补丁文件 | `Editor/Patches/VFInitFilterPatch.cs` |
| 补丁类 | `VFInitFilterPatch.SkipDisabledHook` |
| 目标 VRCFury 类与方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook` |
| 补丁类型 | 钩子过滤前缀 |

## 相关开关

同一钩子子组中的其他开关：

钩子分组只是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片的拆分展示；所有逐钩子开关都位于这一张卡片中。

- [禁用 Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [禁用 Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [禁用 Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [禁用 Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [禁用 Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [禁用 Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [禁用 Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [禁用 Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [禁用 Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [禁用 Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [禁用 Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [禁用 Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [禁用 Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [禁用 XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [禁用 Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [禁用 SDK validation whitelist](./Hook-Whitelist-Patch.md)
- [禁用 Parallel import settings fix](./Hook-Fix-Parallel-Import-Settings.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
