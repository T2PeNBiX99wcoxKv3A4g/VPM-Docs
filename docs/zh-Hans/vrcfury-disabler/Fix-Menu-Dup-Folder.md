# 修正 .dup. 菜单文件夹解析

**修正 .dup. 菜单文件夹解析** 是 VRCFury Disabler **修正** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

VRCFury 会把任何包含 .dup. 的选单文件夹名称都当成重复文件夹索引，因此像 Gear.dup.Backup 这种普通名称会抛出 FormatException，A.dup.-1 这种负数后接会抛出 IndexOutOfRangeException，导致构建中断。

## 开启开关后的行为

只有 .dup. 后面接非负整数时才视为重复语法，其他名称一律当作普通文件夹名称。

`Editor/Patches/MenuManagerPatch.cs`（`MenuManagerPatch.GetSubmenu`）作用于 `VF.Utils.MenuManager.GetSubmenu`。转译器改写该方法的 IL，同时保持整体处理步骤不变。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

含 .dup. 的普通路径不再崩溃，而合法的 .dup.0／.dup.1 重复语法仍与原本完全一样。

## 适用场景

此卡片包含会改变 VRCFury 边界行为的逻辑修复和更窄的跳过开关。构建结果可能与原生 VRCFury 不同，请仔细阅读影响。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `fix_menu_dup_folder` / `io.github.ykysnk.vrcfury-disabler.fix_menu_dup_folder` |
| UI 卡片 | 修正 (`fixes`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/MenuManagerPatch.cs` |
| 补丁类 | `MenuManagerPatch.GetSubmenu` |
| 目标 VRCFury 类与方法 | `VF.Utils.MenuManager.GetSubmenu` |
| 补丁类型 | 转译器 |

## 相关开关

同一卡片中的其他开关：

- [保留使用 Gesture 参数的图层](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 调试哈希重复](./Fix-Debug-HashSet.md)
- [仅在使用 SPS 时移动 SPS 菜单](./SPS-Menu-Move-Only-When-Used.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
