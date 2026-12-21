# 停用 AudioLink Play Mode refresh

**停用 AudioLink Play Mode refresh** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

在播放模式建置後重新啟動啟用中的 AudioLink，讓新渲染器能夠附加。

## 開啟開關後的行為

重新載入腳本時不會初始化這個 VRCFury Hook。

`Editor/Patches/AudioLinkPlayModeRefreshPatch.cs`（`AudioLinkPlayModeRefreshPatch.SkipAudioLinkRefresh`）作用於 `VF.Hooks.AudioLinkFixes.AudioLinkPlayModeRefreshHook.Process`，透過 Harmony 前綴在開關開啟時略過該鉤子。UI 依鉤子在載入時初始化的特性將此開關標記為需要重新載入腳本；請重新載入腳本以乾淨地套用變更。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

第三方工具可能失去重新整理或修正效果，測試建置可能執行額外的上傳回呼。

## 適用時機

這是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分。每個逐鉤子開關預設關閉、顯示紅色重新載入提示，並在重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `hook_audio_link_play_mode_refresh` / `io.github.ykysnk.vrcfury-disabler.hook_audio_link_play_mode_refresh` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 需要 |
| 修補檔案 | `Editor/Patches/AudioLinkPlayModeRefreshPatch.cs` |
| 修補類別 | `AudioLinkPlayModeRefreshPatch.SkipAudioLinkRefresh` |
| 目標 VRCFury 類別與方法 | `VF.Hooks.AudioLinkFixes.AudioLinkPlayModeRefreshHook.Process` |
| 修補類型 | 前綴略過 |

## 相關開關

同一鉤子子群組中的其他開關：

鉤子分組只是文件中對 Unity 介面單一 **自動升級與鉤子** 卡片所做的拆分呈現；所有逐鉤子開關都位於這一個卡片中。

- [停用 Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [停用 Gesture Manager advanced contacts fix](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [停用 Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [停用 Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [停用 CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [停用 Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
