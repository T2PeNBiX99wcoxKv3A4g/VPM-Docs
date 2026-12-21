# 禁用移除默认 Additive 逻辑

**禁用移除默认 Additive 逻辑** 是 VRCFury Disabler **Avatar 结构** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会移除 SDK 的默认 Additive 控制器，避免它在你的设置上额外叠加一层加算动画。

## 开启开关后的行为

保留 Avatar 上的默认 Additive 控制器。

`Editor/Patches/RemoveDefaultControllersPatch.cs`（`RemoveDefaultControllersPatch.SkipRemoveDefaultControllers`）作用于 `VF.Service.RemoveDefaultControllersService.Apply`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

可能会多出额外的 Additive 图层（例如 VRChat 默认姿势／手势加算动作），与你的动画冲突或重复叠加；只有确定需要默认 Additive 控制器时才勾选。

## 适用场景

此卡片涵盖 VRCFury 在构建时对 Avatar 应用的结构修复。关闭某项后会保留你制作的数据，因此构建结果可能与原生 VRCFury 不同。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `remove_default_controllers` / `io.github.ykysnk.vrcfury-disabler.remove_default_controllers` |
| UI 卡片 | Avatar 结构 (`avatar`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/RemoveDefaultControllersPatch.cs` |
| 补丁类 | `RemoveDefaultControllersPatch.SkipRemoveDefaultControllers` |
| 目标 VRCFury 类与方法 | `VF.Service.RemoveDefaultControllersService.Apply` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用 Gesture/FX 图层移动逻辑](./Gesture-FX-Layer-Move.md)
- [禁用遮罩与基础图层自动修正逻辑](./Mask-Base-Fix.md)
- [禁用物件自动重命名逻辑](./Animation-Safe-Rename.md)
- [禁用 Prefab 覆盖还原逻辑](./Prefab-Override-Revert.md)
- [禁用移除多余 Avatar 逻辑](./Remove-Extra-Descriptors.md)
- [禁用 Animator 自动新增/修正逻辑](./Fix-Invalid-Animator.md)
- [禁用修正人形髋部逻辑](./Fix-Humanoid-Hips.md)
- [禁用修正无效图层阵列逻辑](./Fix-Invalid-Layers.md)
- [禁用填补未设定可播放图层逻辑](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白动画逻辑](./Cleanup-Empty-Layers.md)
- [禁用 Write Defaults 自动修正逻辑](./Fix-Write-Defaults.md)
- [禁用修正控制器参数逻辑](./Fix-Bad-Controller-Params.md)
- [禁用重命名重复控制器逻辑](./Unique-Controller-Names.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
