# 禁用参数压缩器逻辑

**禁用参数压缩器逻辑** 是 VRCFury Disabler **自动升级与钩子** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会把表达式参数压缩成产生的同步图层、保存桌面端参数对齐资料并对齐行动装置参数，让开关很多的 Avatar 能压进 VRChat 的 256 位元同步上限。

## 开启开关后的行为

跳过参数压缩与桌面／行动装置对齐，但除错副本与构建报告仍会执行。

`Editor/Patches/ParameterCompressorPatch.cs`（`ParameterCompressorPatch.SkipParameterCompressor`）作用于 `VF.Service.Compressor.ParameterCompressorService.Apply`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

同步参数很多的 Avatar 可能超过上限而无法上传，或桌面与行动装置表现不一致；只有你自己管理表达式参数时才建议勾选。

## 适用场景

此卡片包含自动升级开关和 VRCFury 的编辑器钩子。带红色重新载入提示的开关需要重新载入脚本后生效。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `parameter_compressor` / `io.github.ykysnk.vrcfury-disabler.parameter_compressor` |
| UI 卡片 | 自动升级与钩子 (`hooks`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/ParameterCompressorPatch.cs` |
| 补丁类 | `ParameterCompressorPatch.SkipParameterCompressor` |
| 目标 VRCFury 类与方法 | `VF.Service.Compressor.ParameterCompressorService.Apply` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用升级到 VRCConstraint 逻辑](./Upgrade-To-VRC-Constraints.md)
- [禁用 SPS 触觉自动升级逻辑](./Auto-Upgrade-SPS.md)
- [禁用修正包围盒逻辑](./Bounding-Box-Fix.md)
- [禁用修正描述符碰撞体逻辑](./Original-Contacts-Fix.md)
- [禁用清理临时构建文件逻辑](./Avatar-Preprocess-Cleanup.md)
- [禁用抑制 SDK 警告逻辑](./Suppress-SDK-Warnings.md)
- [禁用变更 Unity 设置逻辑](./Sane-Unity-Settings.md)
- [禁用变更播放模式设置逻辑](./Playmode-Settings.md)
- [禁用延后移除 EditorOnly 逻辑](./Keep-Editoronly-Longer.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
