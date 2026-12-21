# 优化生成资源文件名

**优化生成资源文件名** 是 VRCFury Disabler **优化** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 保存生成资源时，VRCFuryAssetDatabase.MakeFilenameSafe 会逐字符拼接字符串来清理文件名，每处理一个字符都会重新分配整个文件名。

## 开启开关后的行为

改用单个字符缓冲区构造同样的清理、限长和去除首尾空白后的文件名。

`Editor/Patches/VRCFuryAssetDatabasePatch.cs`（`VRCFuryAssetDatabasePatch.OptimizeMakeFilenameSafe`）作用于 `VF.Utils.VRCFuryAssetDatabase.MakeFilenameSafe`。前缀用等价的优化实现替换原本实现。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

VRCFury 保存大量长文件名生成资源时更快；文件名、截断规则和重名处理都不变。

## 适用场景

此卡片包含性能优化开关。构建结果应与原生 VRCFury 一致；开启后可减少构建时间、编辑器开销或控制台噪音。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `optimize_asset_filename` / `io.github.ykysnk.vrcfury-disabler.optimize_asset_filename` |
| UI 卡片 | 优化 (`optimize`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/VRCFuryAssetDatabasePatch.cs` |
| 补丁类 | `VRCFuryAssetDatabasePatch.OptimizeMakeFilenameSafe` |
| 目标 VRCFury 类与方法 | `VF.Utils.VRCFuryAssetDatabase.MakeFilenameSafe` |
| 补丁类型 | 前缀快速替换 |

## 相关开关

同一卡片中的其他开关：

- [优化控制器名称去重](./Optimize-Controller-Name-Dedup.md)
- [禁用动画绑定报告](./Disable-Animation-Binding-Report.md)
- [优化进度更新](./Optimize-Progress-Updates.md)
- [优化按类型查找组件](./Optimize-Get-Component.md)
- [优化着色器属性缓存](./Optimize-Shader-Property-Cache.md)
- [优化保存前验证](./Optimize-PreSave-Verifier.md)
- [优化菜单路径拆分](./Optimize-Menu-Path-Split.md)
- [优化 Gizmo 选择更新](./Optimize-Gizmo-Selection.md)
- [优化 BlendShape 名称列表](./Optimize-Blendshape-Names.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
