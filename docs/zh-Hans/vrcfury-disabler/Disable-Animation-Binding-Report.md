# 禁用动画绑定报告

**禁用动画绑定报告** 是 VRCFury Disabler **优化** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

在编辑器构建时（正式上传时不会执行），VRCFury 会扫描所有控制器、状态、剪辑与执行期驱动器，在被动画驱动的物件上添加 VRCFuryDebugInfo 元件，并写入绑定变更加速构建报告。

## 开启开关后的行为

这些收集、记录、添加除错元件与写入报告的动作全部跳过。

`Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs`（`AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording`）作用于 `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges`。Harmony 前缀返回 `false`，完全跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

编辑器／测试构建会变快，物件上也不会多出除错元件；Inspector 里的「什么在驱动这个物件」除错资讯与构建报告对应段落不再产生，但构建出的 Avatar 与 VRChat 上传不受影响。

## 适用场景

此卡片包含性能优化开关。构建结果应与原生 VRCFury 一致；开启后可减少构建时间、编辑器开销或控制台噪音。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `disable_animation_binding_report` / `io.github.ykysnk.vrcfury-disabler.disable_animation_binding_report` |
| UI 卡片 | 优化 (`optimize`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs` |
| 补丁类 | `AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording` |
| 目标 VRCFury 类与方法 | `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges` |
| 补丁类型 | 前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [优化控制器名称去重](./Optimize-Controller-Name-Dedup.md)
- [优化进度更新](./Optimize-Progress-Updates.md)
- [优化按类型查找组件](./Optimize-Get-Component.md)
- [优化着色器属性缓存](./Optimize-Shader-Property-Cache.md)
- [优化保存前验证](./Optimize-PreSave-Verifier.md)
- [优化菜单路径拆分](./Optimize-Menu-Path-Split.md)
- [优化生成资源文件名](./Optimize-Asset-Filename.md)
- [优化 Gizmo 选择更新](./Optimize-Gizmo-Selection.md)
- [优化 BlendShape 名称列表](./Optimize-Blendshape-Names.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
