# 优化控制器名称去重

**优化控制器名称去重** 是 VRCFury Disabler **优化** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 在产生唯一图层与状态名称时，会对每个候选名称用 List.Contains 线性扫描持续增长的清单，在重复名称很多的控制器上是 O(n²)，速度会变慢。

## 开启开关后的行为

改为逐步维护哈希集合，每次查找几乎都是 O(1)，同时产生完全相同的名称。

`Editor/Patches/MakeControllerNamesUniqueServicePatch.cs`（`MakeControllerNamesUniqueServicePatch.OptimizeLayerNameDedup`, `MakeControllerNamesUniqueServicePatch.OptimizeStateNameDedup`）作用于 `VF.Service.MakeControllerNamesUniqueService.MakeLayerNamesUnique`, `VF.Service.MakeControllerNamesUniqueService.MakeStateNamesUnique`。转译器改写该方法的 IL，同时保持整体处理步骤不变。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

图层／状态很多的大型控制器构建更快；输出的名称、编号、顺序与 Avatar 行为完全一致。

## 适用场景

此卡片包含性能优化开关。构建结果应与原生 VRCFury 一致；开启后可减少构建时间、编辑器开销或控制台噪音。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `optimize_controller_name_dedup` / `io.github.ykysnk.vrcfury-disabler.optimize_controller_name_dedup` |
| UI 卡片 | 优化 (`optimize`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/MakeControllerNamesUniqueServicePatch.cs` |
| 补丁类 | `MakeControllerNamesUniqueServicePatch.OptimizeLayerNameDedup`, `MakeControllerNamesUniqueServicePatch.OptimizeStateNameDedup` |
| 目标 VRCFury 类与方法 | `VF.Service.MakeControllerNamesUniqueService.MakeLayerNamesUnique`, `VF.Service.MakeControllerNamesUniqueService.MakeStateNamesUnique` |
| 补丁类型 | 转译器 |

## 相关开关

同一卡片中的其他开关：

- [禁用动画绑定报告](./Disable-Animation-Binding-Report.md)
- [优化进度更新](./Optimize-Progress-Updates.md)
- [优化按类型查找组件](./Optimize-Get-Component.md)
- [优化着色器属性缓存](./Optimize-Shader-Property-Cache.md)
- [优化保存前验证](./Optimize-PreSave-Verifier.md)
- [优化菜单路径拆分](./Optimize-Menu-Path-Split.md)
- [优化生成资源文件名](./Optimize-Asset-Filename.md)
- [优化 Gizmo 选择更新](./Optimize-Gizmo-Selection.md)
- [优化 BlendShape 名称列表](./Optimize-Blendshape-Names.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
