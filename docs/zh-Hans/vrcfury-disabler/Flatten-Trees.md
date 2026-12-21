# 禁用扁平化动画树逻辑

**禁用扁平化动画树逻辑** 是 VRCFury Disabler **控制器与动画** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 在优化控制器时会移除永远为真／假的条件，并合并多余的混合树子节点与重复剪辑。

## 开启开关后的行为

保留原始混合树分支与剪辑。

`Editor/Patches/FlattenTreesPatch.cs`（`FlattenTreesPatch.SkipFlattenTrees`）作用于 `VF.Service.TreeFlatteningService.Optimize`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

动画行为与参数逻辑不变，但因为多余分支没有被移除，FX 控制器可能变大、变慢；只有想保留原始树状结构时才建议保持停用。

## 适用场景

此卡片涵盖 VRCFury 对控制器、参数、混合树和选单的重写方式。构建出的控制器或同步开销可能与原生 VRCFury 不同。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `flatten_trees` / `io.github.ykysnk.vrcfury-disabler.flatten_trees` |
| UI 卡片 | 控制器与动画 (`controllers`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/FlattenTreesPatch.cs` |
| 补丁类 | `FlattenTreesPatch.SkipFlattenTrees` |
| 目标 VRCFury 类与方法 | `VF.Service.TreeFlatteningService.Optimize` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [禁用取消同步 AAP 参数逻辑](./Unsync-AAP-Parameters.md)
- [禁用取消同步 VRChat 全局参数逻辑](./Unsync-VRC-Globals.md)
- [禁用拆分本地同步驱动器逻辑](./Local-Synced-Drivers.md)
- [禁用 Layer to Tree 优化逻辑](./Layer-To-Tree.md)
- [禁用加权 AAP 保护逻辑](./Fix-Partially-Weighted-Aaps.md)
- [禁用修正混合树长度逻辑](./Fix-Tree-Length.md)
- [禁用填补空动作逻辑](./Fix-Empty-Motion.md)
- [禁用分离描述符 BlendShape 逻辑](./Separate-Descriptor-Blendshapes.md)
- [禁用解决 Action 冲突逻辑](./Action-Conflict-Resolver.md)
- [禁用解决追踪冲突逻辑](./Tracking-Conflict-Resolver.md)
- [禁用菜单排序与清理逻辑](./Finalize-Menu.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
