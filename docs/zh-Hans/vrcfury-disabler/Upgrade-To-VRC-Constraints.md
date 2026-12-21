# 禁用升级到 VRCConstraint 逻辑

**禁用升级到 VRCConstraint 逻辑** 是 VRCFury Disabler **自动升级与钩子** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会自动把支持的 Unity 约束（Parent、Position、Rotation、Aim、LookAt）转换成 VRCConstraints，以获得较佳效能与 VRChat 兼容性。

## 开启开关后的行为

保留原本的 Unity 约束。

`Editor/Patches/UpgradeToVrcConstraintsPatch.cs`（`UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints`）作用于 `VF.Service.UpgradeToVrcConstraintsService.Apply`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

Avatar 会继续使用标准 Unity 约束，效能较差且无法使用 VRCConstraint 专属功能，但原有行为通常会保留；之后需要 VRCConstraints 时请自行转换。

## 适用场景

此卡片包含自动升级开关和 VRCFury 的编辑器钩子。带红色重新载入提示的开关需要重新载入脚本后生效。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `upgrade_to_vrc_constraints` / `io.github.ykysnk.vrcfury-disabler.upgrade_to_vrc_constraints` |
| UI 卡片 | 自动升级与钩子 (`hooks`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/UpgradeToVrcConstraintsPatch.cs` |
| 补丁类 | `UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints` |
| 目标 VRCFury 类与方法 | `VF.Service.UpgradeToVrcConstraintsService.Apply` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用参数压缩器逻辑](./Parameter-Compressor.md)
- [禁用 SPS 触觉自动升级逻辑](./Auto-Upgrade-SPS.md)
- [禁用修正包围盒逻辑](./Bounding-Box-Fix.md)
- [禁用修正描述符碰撞体逻辑](./Original-Contacts-Fix.md)
- [禁用清理临时构建文件逻辑](./Avatar-Preprocess-Cleanup.md)
- [禁用抑制 SDK 警告逻辑](./Suppress-SDK-Warnings.md)
- [禁用变更 Unity 设置逻辑](./Sane-Unity-Settings.md)
- [禁用变更播放模式设置逻辑](./Playmode-Settings.md)
- [禁用延后移除 EditorOnly 逻辑](./Keep-Editoronly-Longer.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
