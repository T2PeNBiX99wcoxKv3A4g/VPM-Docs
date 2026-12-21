# 修正 Avatar 调试哈希重复

**修正 Avatar 调试哈希重复** 是 VRCFury Disabler **修正** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

RebuildDebugHashes 会在不清空清單的情况下把状态哈希追加到 avatar.animationHashSet，所以重复测试构建或进入播放模式时，重复项目会一直累积，让保存的描述符资料越来越大。

## 开启开关后的行为

会用相同内容重建状态映射，但重建前先清空既有调试哈希并移除重复项目。

`Editor/Patches/FixDebugHashSetPatch.cs`（`FixDebugHashSetPatch.RebuildDebugHashes`）作用于 `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes`。前缀与后缀在原本方法前后修复数据。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

除错面板仍能正确对应状态，只会清除过期重复资料与多余容量；实际执行行为不变。

## 适用场景

此卡片包含会改变 VRCFury 边界行为的逻辑修复和更窄的跳过开关。构建结果可能与原生 VRCFury 不同，请仔细阅读影响。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `fix_debug_hashset` / `io.github.ykysnk.vrcfury-disabler.fix_debug_hashset` |
| UI 卡片 | 修正 (`fixes`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/FixDebugHashSetPatch.cs` |
| 补丁类 | `FixDebugHashSetPatch.RebuildDebugHashes` |
| 目标 VRCFury 类与方法 | `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes` |
| 补丁类型 | 前缀 + 后缀修复 |

## 相关开关

同一卡片中的其他开关：

- [保留使用 Gesture 参数的图层](./Fix-Gesture-Parameter-Layers.md)
- [修正 .dup. 菜单文件夹解析](./Fix-Menu-Dup-Folder.md)
- [仅在使用 SPS 时移动 SPS 菜单](./SPS-Menu-Move-Only-When-Used.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
