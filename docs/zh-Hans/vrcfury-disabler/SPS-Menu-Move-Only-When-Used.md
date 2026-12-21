# 仅在使用 SPS 时移动 SPS 菜单

**仅在使用 SPS 时移动 SPS 菜单** 是 VRCFury Disabler **修正** 卡片中的一个开关。它默认关闭，按用户保存在 `EditorPrefs` 中，并以可选的 Harmony 补丁形式作用于 VRCFury。

## VRCFury 原本的行为

SpsOptionsService.MoveMenus 会在每次构建 Avatar 时运行；即使 Avatar 没有 VRCFury SPS Plug、Socket 或 SPS Options 组件，也会把根目录的 Holes、Sockets、SPS 菜单移到 SPS 菜单并覆写 SPS 图标。

## 开启开关后的行为

只有 Avatar 上没有 VRCFuryHapticPlug、VRCFuryHapticSocket 或 SPS Options 功能时才跳过菜单移动与图标设置；实际使用 SPS 的构建仍保留正常的菜单移动与 Legacy Mode 行为。

`Editor/Patches/SpsMenuMovePatch.cs`（`SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed`）作用于 `VF.Service.SpsOptionsService.MoveMenus`。前缀只在特定条件下跳过原本的 VRCFury 方法。 共享的 `Loader` 会在设置变更时应用补丁；关闭开关会移除补丁并恢复 VRCFury 的原本行为。

当开关关闭（默认）时，不会应用这些补丁，VRCFury 保持上述原本行为。

## 影响与风险

未使用 SPS 的 Avatar 不会被动到无关的 Holes/Sockets/SPS 菜单和图标；包含 SPS 组件的 Avatar 仍会照常生成并移动菜单。

## 适用场景

此卡片包含会改变 VRCFury 边界行为的逻辑修复和更窄的跳过开关。构建结果可能与原生 VRCFury 不同，请仔细阅读影响。

- 当原本行为对你的 Avatar 或工作流造成具体问题、上述开启后的行为可以解决该问题，并且你能接受本页描述的影响时再开启。
- 普通 VRCFury 构建请保持关闭；如果出现所述影响，请重新关闭。关闭后会恢复 VRCFury 的原本行为（需要重新载入脚本的开关在重载后生效）。

## 技术细节

| 项目 | 内容 |
| --- | --- |
| 开关 ID | `sps_menu_move_only_when_used` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move_only_when_used` |
| UI 卡片 | 修正 (`fixes`) |
| 默认状态 | 关闭 |
| 重新载入脚本 | 不需要 |
| 补丁文件 | `Editor/Patches/SpsMenuMovePatch.cs` |
| 补丁类 | `SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed` |
| 目标 VRCFury 类与方法 | `VF.Service.SpsOptionsService.MoveMenus` |
| 补丁类型 | 条件前缀跳过 |

## 相关开关

同一卡片中的其他开关：

- [保留使用 Gesture 参数的图层](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 调试哈希重复](./Fix-Debug-HashSet.md)
- [修正 .dup. 菜单文件夹解析](./Fix-Menu-Dup-Folder.md)

相关页面：[概述](./Overview.md) · [界面](./Interface.md) · [重新载入](./Reloading.md)
