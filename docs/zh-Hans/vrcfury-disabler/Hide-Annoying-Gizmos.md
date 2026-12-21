# 禁用隐藏新增 Gizmo 逻辑

**禁用隐藏新增 Gizmo 逻辑** 是 VRCFury Disabler **菜单、资源与物理** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会为新加入的接触、灯光与 PhysBone 加上 VRCFuryHideGizmoUnlessSelected，让它们在场景中的 Gizmo 只有选中时才显示。

## 开启开关后的行为

不会加入这些辅助元件。

`Editor/Patches/HideAnnoyingGizmosPatch.cs`（`HideAnnoyingGizmosPatch`）作用于 `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

新增的接触、灯光与 PhysBone 会在 Scene 视图显示 Gizmo，画面可能变杂，但执行时行为与构建出的 Avatar 不受影响；需要时请自行隐藏或删除元件。

## 适用场景

此卡片涵盖 VRCFury 在构建后的 Avatar 或场景中处理的选单、贴图、音频、物理、调试辅助与 SPS 选单处理。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `hide_annoying_gizmos` / `io.github.ykysnk.vrcfury-disabler.hide_annoying_gizmos` |
| UI 卡片 | 菜单、资源与物理 (`assets`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/HideAnnoyingGizmosPatch.cs` |
| 补丁类 | `HideAnnoyingGizmosPatch` |
| 目标 VRCFury 类与方法 | `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用启用 PhysBone 动画逻辑](./Fix-Animated-Physbones.md)
- [禁用修正粒子系统逻辑](./Fix-Particle-Systems.md)
- [禁用修正 Avatar 音频逻辑](./Fix-Audio.md)
- [禁用菜单图标优化逻辑](./Fix-Menu-Icon-Textures.md)
- [禁用修正 Mipmap Streaming 逻辑](./Fix-Mipmap-Streaming.md)
- [禁用新增调试参数逻辑](./Add-Debug-Parameter.md)
- [禁用 SPS 菜单移动逻辑](./SPS-Menu-Move.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
