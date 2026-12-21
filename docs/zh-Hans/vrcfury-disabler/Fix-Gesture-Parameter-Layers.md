# 保留使用 Gesture 参数的图层

**保留使用 Gesture 参数的图层** 是 VRCFury Disabler **修正** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

FixGestureFxConflict 只检查动画剪辑的绑定类型（Muscle、AAP、FX），因此只操作 FX 属性的 Gesture 图层会被当成放错位置的 FX 图层并整体移到 FX，即使它的 transition、混合树、状态参数或 Parameter Driver 依赖 Gesture 控制器中声明的参数。

## 开启开关后的行为

移动前也会检查图层引用的所有参数；如果引用了 Gesture 控制器声明的参数，就把图层同时保留在 Gesture 与 FX，参数逻辑和行为保留在 Gesture，FX 绑定保留在 FX。

`Editor/Patches/FixMasksServicePatch.cs`（`FixMasksServicePatch.KeepGestureParameterLayers`）作用于 `VF.Service.FixMasksService.FixGestureFxConflict`。转译器改写该方法的 IL，同时保持整体处理步骤不变。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

读取或修改 Gesture 控制器参数的 Gesture 图层可以继续在 Gesture 正常工作，不会失去对参数的访问；真正只属于 FX 的图层仍照常移动，只有依赖 Gesture 声明参数的图层会同时保留在两边。

## 适用场景

此卡片包含会改变 VRCFury 边界行为的逻辑修复和更窄的跳过开关。构建结果可能与原生 VRCFury 不同，请仔细阅读影响。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `fix_gesture_parameter_layers` / `io.github.ykysnk.vrcfury-disabler.fix_gesture_parameter_layers` |
| UI 卡片 | 修正 (`fixes`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/FixMasksServicePatch.cs` |
| 补丁类 | `FixMasksServicePatch.KeepGestureParameterLayers` |
| 目标 VRCFury 类与方法 | `VF.Service.FixMasksService.FixGestureFxConflict` |
| 补丁类型 | 转译器 |

## 相关开关

同一卡片中的其他开关：

- [修正 Avatar 调试哈希重复](./Fix-Debug-HashSet.md)
- [修正 .dup. 菜单文件夹解析](./Fix-Menu-Dup-Folder.md)
- [仅在使用 SPS 时移动 SPS 菜单](./SPS-Menu-Move-Only-When-Used.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
