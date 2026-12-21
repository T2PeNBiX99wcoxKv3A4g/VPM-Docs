# 修正 Avatar 除錯雜湊重複

**修正 Avatar 除錯雜湊重複** 是 VRCFury Disabler **修正** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

RebuildDebugHashes 會在不清空清單的情況下把狀態雜湊追加到 avatar.animationHashSet，所以重複測試建置或進入播放模式時，重複項目會一直累積，讓儲存的描述符資料越來越大。

## 開啟開關後的行為

會用相同內容重建狀態對應，但重建前先清空既有除錯雜湊並移除重複項目。

`Editor/Patches/FixDebugHashSetPatch.cs`（`FixDebugHashSetPatch.RebuildDebugHashes`）作用於 `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes`。前綴與後綴在原本方法前後修復資料。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

除錯面板仍能正確對應狀態，只會清除過期重複資料與多餘容量；實際執行行為不變。

## 適用時機

此卡片包含會改變 VRCFury 邊界行為的邏輯修正與較窄的略過開關。建置結果可能與原生 VRCFury 不同，請仔細閱讀影響。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_debug_hashset` / `io.github.ykysnk.vrcfury-disabler.fix_debug_hashset` |
| UI 卡片 | 修正 (`fixes`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixDebugHashSetPatch.cs` |
| 修補類別 | `FixDebugHashSetPatch.RebuildDebugHashes` |
| 目標 VRCFury 類別與方法 | `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes` |
| 修補類型 | 前綴 + 後綴修復 |

## 相關開關

同一卡片中的其他開關：

- [保留使用 Gesture 參數的圖層](./Fix-Gesture-Parameter-Layers.md)
- [修正 .dup. 選單資料夾解析](./Fix-Menu-Dup-Folder.md)
- [僅在使用 SPS 時移動 SPS 選單](./SPS-Menu-Move-Only-When-Used.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
