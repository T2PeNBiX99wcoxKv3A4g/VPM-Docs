# 停用 Skip postprocessors for VRCFury writes

**停用 Skip postprocessors for VRCFury writes** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

在 VRCFury 寫入自行產生的資源時抑制資源後處理器。

## 開啟開關後的行為

重新載入腳本時不會初始化這個 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用於 `VF.Hooks.VFInitHook.IsValid`。此開關開啟時，前綴會對鉤子類別 `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook` 回傳 `false`，因此下次載入腳本時 VRCFury 不會初始化該鉤子。由於鉤子初始化發生在腳本載入時，此開關標記為需要重新載入腳本。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

Unity 可能重新遇到此補丁原本修正的編輯器問題，或在 VRCFury 寫入資源時執行額外後處理器。

## 適用時機

這是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分。每個逐鉤子開關預設關閉、顯示紅色重新載入提示，並在重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `hook_skip_asset_postprocessors_for_vrcf_asset_writes` / `io.github.ykysnk.vrcfury-disabler.hook_skip_asset_postprocessors_for_vrcf_asset_writes` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 需要 |
| 修補檔案 | `Editor/Patches/VFInitFilterPatch.cs` |
| 修補類別 | `VFInitFilterPatch.SkipDisabledHook` |
| 目標 VRCFury 類別與方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.SkipAssetPostprocessorsForVrcfAssetWritesHook` |
| 修補類型 | 鉤子過濾前綴 |

## 相關開關

同一鉤子子群組中的其他開關：

鉤子分組只是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分呈現；所有逐鉤子開關都位於這一個卡片中。

- [停用 Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [停用 Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [停用 Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [停用 Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [停用 Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [停用 Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
