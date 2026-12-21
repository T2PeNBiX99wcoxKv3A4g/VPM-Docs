# 禁用 Expression parameter inspector fix

**禁用 Expression parameter inspector fix** 是 VRCFury Disabler **自动升级与钩子** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

避免 Unity 6 在检视器绑定 Expression Parameter 时重置位宽与符号。

## 开启开关后的行为

重新载入脚本时不会初始化这个 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用于 `VF.Hooks.VFInitHook.IsValid`。此开关开启时，前缀会对钩子类 `VF.Hooks.VrcsdkFixes.FixExpressionParameterInspectorHook` 返回 `false`，因此下次载入脚本时 VRCFury 不会初始化该钩子。由于钩子初始化发生在脚本载入时，此开关标记为需要重新载入脚本。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

SDK 面板可能显示额外提示或警告、丢失编辑，或在播放模式出现界面问题。

## 适用场景

这是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片所做的拆分。每个逐钩子开关默认关闭，显示红色重新载入提示，并在重新载入脚本后生效。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `hook_fix_expression_parameter_inspector` / `io.github.ykysnk.vrcfury-disabler.hook_fix_expression_parameter_inspector` |
| UI 卡片 | 自动升级与钩子 (`hooks`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 需要 |
| 补丁文件 | `Editor/Patches/VFInitFilterPatch.cs` |
| 补丁类 | `VFInitFilterPatch.SkipDisabledHook` |
| 目标 VRCFury 类与方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixExpressionParameterInspectorHook` |
| 补丁类型 | 钩子过滤前缀 |

## 相关开关

同一钩子子组中的其他开关：

钩子分组只是文档中对 Unity 界面里单个 **自动升级与钩子** 卡片的拆分展示；所有逐钩子开关都位于这一张卡片中。

- [禁用 SDK control panel in Play Mode](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [禁用 SDK builder tab default](./Hook-Default-To-Builder-Tab.md)
- [禁用 Hide Unity 2022 recommendation](./Hook-Hide-Unity-2022-Recommendation.md)
- [禁用 Hide generated XR settings](./Hook-Hide-XR-Settings.md)
- [禁用 SDK inspector saving fix](./Hook-Fix-Inspector-Saving.md)
- [禁用 Layer mask undo fix](./Hook-Fix-Layer-Mask-Undo.md)
- [禁用 Destroyed avatar selector fix](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [禁用 Test upload thumbnail error fix](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [禁用 Contact receiver inspector refresh](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [禁用 Remove dead SDK editors](./Hook-Remove-Dead-Editors.md)
- [禁用 Skip TMP Essentials prompt](./Hook-Skip-TMP-Essentials-Prompt.md)
- [禁用 Suppress blueprint warning](./Hook-Suppress-Blueprint-Warning.md)
- [禁用 SDK validator platform fix](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [禁用 Unowned avatar clear crash fix](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [禁用 Allow missing Animator error fix](./Hook-Allow-Missing-Animator.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
