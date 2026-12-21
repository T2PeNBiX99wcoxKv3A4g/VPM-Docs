# 停用 Disable UdonBehaviour OnDisable in teardown

**停用 Disable UdonBehaviour OnDisable in teardown** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

避免在播放模式結束清理階段觸發 UdonBehaviour.OnDisable。

## 開啟開關後的行為

重新載入腳本時不會初始化這個 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用於 `VF.Hooks.VFInitHook.IsValid`。此開關開啟時，前綴會對鉤子類別 `VF.Hooks.VrcsdkFixes.DisableUdonBehaviourOnDisableOutsidePlaymodeHook` 回傳 `false`，因此下次載入腳本時 VRCFury 不會初始化該鉤子。由於鉤子初始化發生在腳本載入時，此開關標記為需要重新載入腳本。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

世界專案可能重新遇到此補丁原本修正的 SDK／ClientSim／UdonSharp 問題。

## 適用時機

這是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分。每個逐鉤子開關預設關閉、顯示紅色重新載入提示，並在重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `hook_disable_udon_behaviour_on_disable_outside_playmode` / `io.github.ykysnk.vrcfury-disabler.hook_disable_udon_behaviour_on_disable_outside_playmode` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 需要 |
| 修補檔案 | `Editor/Patches/VFInitFilterPatch.cs` |
| 修補類別 | `VFInitFilterPatch.SkipDisabledHook` |
| 目標 VRCFury 類別與方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.DisableUdonBehaviourOnDisableOutsidePlaymodeHook` |
| 修補類型 | 鉤子過濾前綴 |

## 相關開關

同一鉤子子群組中的其他開關：

鉤子分組只是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分呈現；所有逐鉤子開關都位於這一個卡片中。

- [停用 Restore Udon materials for Play Mode](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [停用 ClientSim EditorOnly cleanup timing fix](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [停用 ClientSim networking reset fix](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [停用 ClientSim player storage save gate](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [停用 World build flag on Build and Reload](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [停用 Speed up UdonSharp upgrades](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [停用 Suppress Udon console spam](./Hook-Suppress-Udon-Console-Spam.md)
- [停用 UdonSharp script creation path fix](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [停用 UdonSharp inspector first-draw fix](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [停用 Udon serialization null crash fix](./Hook-Value-Cannot-Be-Null-Fix.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
