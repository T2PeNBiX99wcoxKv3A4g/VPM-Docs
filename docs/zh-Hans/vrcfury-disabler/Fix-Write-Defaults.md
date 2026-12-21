# 禁用 Write Defaults 自动修正逻辑

**禁用 Write Defaults 自动修正逻辑** 是 VRCFury Disabler **Avatar 结构** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会扫描控制器是否混用 Write Defaults；发现异常时会弹出修正询问，并把选定的 Write Defaults 策略套用到受管理图层（明确设定时则套用到全部图层）。

## 开启开关后的行为

跳过自动扫描、询问与修正，且不会自动改动未受管理图层；明确的 FixWriteDefaults 组件与 MMD 兼容设定仍照自己的设定执行。

`Editor/Patches/FixWriteDefaultsPatch.cs`（`FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy`）作用于 `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy`。前缀只在特定条件下跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

混用问题可能保留，导致姿势错误、数值卡住或 VRChat 警告；只有你自己掌控 Write Defaults 时才建议勾选。

## 适用场景

此卡片涵盖 VRCFury 在构建时对 Avatar 应用的结构修复。关闭某项后会保留你制作的数据，因此构建结果可能与原生 VRCFury 不同。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `fix_write_defaults` / `io.github.ykysnk.vrcfury-disabler.fix_write_defaults` |
| UI 卡片 | Avatar 结构 (`avatar`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/FixWriteDefaultsPatch.cs` |
| 补丁类 | `FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy` |
| 目标 VRCFury 类与方法 | `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy` |
| 补丁类型 | 条件前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用 Gesture/FX 图层移动逻辑](./Gesture-FX-Layer-Move.md)
- [禁用遮罩与基础图层自动修正逻辑](./Mask-Base-Fix.md)
- [禁用物件自动重命名逻辑](./Animation-Safe-Rename.md)
- [禁用 Prefab 覆盖还原逻辑](./Prefab-Override-Revert.md)
- [禁用移除多余 Avatar 逻辑](./Remove-Extra-Descriptors.md)
- [禁用 Animator 自动新增/修正逻辑](./Fix-Invalid-Animator.md)
- [禁用移除默认 Additive 逻辑](./Remove-Default-Controllers.md)
- [禁用修正人形髋部逻辑](./Fix-Humanoid-Hips.md)
- [禁用修正无效图层阵列逻辑](./Fix-Invalid-Layers.md)
- [禁用填补未设定可播放图层逻辑](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白动画逻辑](./Cleanup-Empty-Layers.md)
- [禁用修正控制器参数逻辑](./Fix-Bad-Controller-Params.md)
- [禁用重命名重复控制器逻辑](./Unique-Controller-Names.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
