# 停用 Parallel import settings fix

**停用 Parallel import settings fix** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

修正平行匯入工作處理程序中 SDK Kaiser 紋理匯入設定與 DPID 的問題。

## 開啟開關後的行為

重新載入腳本時不會初始化這個 VRCFury Hook。

`Editor/Patches/FixParallelImportSettingsPatch.cs`（`FixParallelImportSettingsPatch.SkipParallelImportSettings`）作用於 `VF.Hooks.VrcsdkFixes.FixParallelImportSettingsHook.Init`，透過 Harmony 前綴在開關開啟時略過該鉤子。UI 依鉤子在載入時初始化的特性將此開關標記為需要重新載入腳本；請重新載入腳本以乾淨地套用變更。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

VRCFury Avatar 可能重新遇到此補丁原本修正的 SDK Avatar 問題。

## 適用時機

這是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分。每個逐鉤子開關預設關閉、顯示紅色重新載入提示，並在重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `hook_fix_parallel_import_settings` / `io.github.ykysnk.vrcfury-disabler.hook_fix_parallel_import_settings` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 需要 |
| 修補檔案 | `Editor/Patches/FixParallelImportSettingsPatch.cs` |
| 修補類別 | `FixParallelImportSettingsPatch.SkipParallelImportSettings` |
| 目標 VRCFury 類別與方法 | `VF.Hooks.VrcsdkFixes.FixParallelImportSettingsHook.Init` |
| 修補類型 | 前綴略過 |

## 相關開關

同一鉤子子群組中的其他開關：

鉤子分組只是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分呈現；所有逐鉤子開關都位於這一個卡片中。

- [停用 Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [停用 Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [停用 Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [停用 Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [停用 Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [停用 Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [停用 Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [停用 Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [停用 Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [停用 Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [停用 Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [停用 Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [停用 Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [停用 Stop SDK SaveAssets on domain reload](./Hook-Fix-VRCSDK-Saving-Everything-On-Domain-Reload.md)
- [停用 XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [停用 Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [停用 SDK validation whitelist](./Hook-Whitelist-Patch.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
