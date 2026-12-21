# 停用 InputField validate during refresh fix

**停用 InputField validate during refresh fix** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

在 AssetDatabase 重新整理期間阻止 InputField.OnValidate，避免內部警告。

## 開啟開關後的行為

重新載入腳本時不會初始化這個 VRCFury Hook。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）作用於 `VF.Hooks.VFInitHook.IsValid`。此開關開啟時，前綴會對鉤子類別 `VF.Hooks.UnityFixes.InputFieldOnValidateDuringRefreshHook` 回傳 `false`，因此下次載入腳本時 VRCFury 不會初始化該鉤子。由於鉤子初始化發生在腳本載入時，此開關標記為需要重新載入腳本。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

Unity 編輯器選單與介面恢復原生行為，VRCFury 的介面便利功能與修正會消失。

## 適用時機

這是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分。每個逐鉤子開關預設關閉、顯示紅色重新載入提示，並在重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `hook_input_field_on_validate_during_refresh` / `io.github.ykysnk.vrcfury-disabler.hook_input_field_on_validate_during_refresh` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 需要 |
| 修補檔案 | `Editor/Patches/VFInitFilterPatch.cs` |
| 修補類別 | `VFInitFilterPatch.SkipDisabledHook` |
| 目標 VRCFury 類別與方法 | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.InputFieldOnValidateDuringRefreshHook` |
| 修補類型 | 鉤子過濾前綴 |

## 相關開關

同一鉤子子群組中的其他開關：

鉤子分組只是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分呈現；所有逐鉤子開關都位於這一個卡片中。

- [停用 VRCFury editor menus](./Hook-Editor-Menu.md)
- [停用 Avatar Add Component menu cleanup](./Hook-Avatar-Component-Menu.md)
- [停用 Compact collapsed inspector headers](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [停用 Cache BlendTree editor ranges](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [停用 Animator layer scroll fix](./Hook-Fix-Animator-Layer-Scroll.md)
- [停用 BlendTree parameter sync optimization](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [停用 Focus Project on asset ping](./Hook-Focus-Project-On-Asset-Ping.md)
- [停用 Open sub-asset clip in Animation window](./Hook-Open-Animation-Clip.md)
- [停用 Prevent state drag in live link](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [停用 Release disposed list binding fix](./Hook-Release-Disposed-List-Binding.md)
- [停用 SPS selection outline filter](./Hook-SPS-Selection-Outline.md)
- [停用 Animator preview in Play Mode fix](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [停用 Duplicate Animator window fix](./Hook-Fix-Dup-Animator-Window.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
