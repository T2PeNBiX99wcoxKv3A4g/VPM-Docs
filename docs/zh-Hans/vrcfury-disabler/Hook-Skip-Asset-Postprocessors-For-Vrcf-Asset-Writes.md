# 禁用 Skip postprocessors for VRCFury writes

**禁用 Skip postprocessors for VRCFury writes** 是 VRCFury Disabler **自动升级与钩子** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

在 VRCFury 写入自行生成的资源时抑制资源后处理器。

## 开启开关后的行为

重新载入脚本时不会初始化这个 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用于 `VF.Hooks.VFInitHook.IsValid`。此开关开启时，前缀会对钩子类 `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook` 返回 `false`，因此下次载入脚本时 VRCFury 不会初始化该钩子。由于钩子初始化发生在脚本载入时，此开关标记为需要重新载入脚本。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

Unity 可能重新遇到此补丁原本修正的编辑器问题，或在 VRCFury 写入资源时执行额外后处理器。

## 适用场景

这是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片所做的拆分。每个逐钩子开关默认关闭，显示红色重新载入提示，并在重新载入脚本后生效。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `hook_skip_asset_postprocessors_for_vrcf_asset_writes` / `io.github.ykysnk.vrcfury-disabler.hook_skip_asset_postprocessors_for_vrcf_asset_writes` |
| UI 卡片 | 自动升级与钩子 (`hooks`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 需要 |
| 补丁文件 | `Editor/Patches/VFInitFilterPatch.cs` |
| 补丁类 | `VFInitFilterPatch.SkipDisabledHook` |
| 目标 VRCFury 类与方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook` |
| 补丁类型 | 钩子过滤前缀 |

## 相关开关

同一钩子子组中的其他开关：

钩子分组只是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片的拆分展示；所有逐钩子开关都位于这一张卡片中。

- [禁用 Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [禁用 Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [禁用 Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [禁用 Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [禁用 Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [禁用 Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
