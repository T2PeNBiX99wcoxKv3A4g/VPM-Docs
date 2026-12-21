# 禁用 VRCFury 进度窗口

**禁用 VRCFury 进度窗口** 是 VRCFury Disabler **进度窗口** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会在 Avatar 与 World 构建期间打开自己的进度弹窗，并在每个步骤重绘。

## 开启开关后的行为

不创建这个弹窗，改为把进度显示在 Unity 内置进度条与 Console 日志中，构建结束时清除进度条。

`Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs`（`VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch`）作用于 `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process`。转译器改写该方法的 IL，同时保持整体处理步骤不变。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

可避免自订窗口抢焦点、泄漏或阻碍上传等问题，不会改变构建结果；批次模式构建不会显示进度。

## 适用场景

此卡片只影响 VRCFury 构建时的进度界面（以及日志），不会改变构建出的 Avatar 或世界。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

> **说明:** 在 Avatar 和 World 构建期间移除 VRCFury 的自定义进度窗口。如果原窗口会泄漏或导致无法上传，请启用此选项。更改将在下一次构建时生效。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `progress-window-rewrite` / `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite` |
| UI 卡片 | 进度窗口 (`window`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs` |
| 补丁类 | `VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch` |
| 目标 VRCFury 类与方法 | `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process` |
| 补丁类型 | 转译器 |

## 相关开关

此卡片中没有其他开关。

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
