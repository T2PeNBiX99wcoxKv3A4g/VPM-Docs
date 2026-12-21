# 禁用 VRCFury 進度視窗

**禁用 VRCFury 進度視窗** 是 VRCFury Disabler **進度視窗** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會在 Avatar 與 World 建置期間開啟自己的進度彈窗，並在每個步驟重繪。

## 開啟開關後的行為

不建立這個彈窗，改為把進度顯示在 Unity 內建進度條與 Console 日誌中，建置結束時清除進度條。

`Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs`（`VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch`）作用於 `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process`。轉譯器改寫該方法的 IL，同時維持整體處理步驟不變。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

可避免自訂視窗搶焦點、洩漏或阻礙上傳等問題，不會改變建置結果；批次模式建置不會顯示進度。

## 適用時機

此卡片只影響 VRCFury 建置時的進度介面（以及日誌），不會改變建置出的 Avatar 或世界。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

> **說明:** 在 Avatar 與 World 建置期間移除 VRCFury 的自訂進度視窗。如果原生視窗會洩漏或導致無法上傳，請啟用此選項。變更會在下一次建置時生效。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `progress-window-rewrite` / `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite` |
| UI 卡片 | 進度視窗 (`window`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs` |
| 修補類別 | `VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch` |
| 目標 VRCFury 類別與方法 | `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process` |
| 修補類型 | 轉譯器 |

## 相關開關

此卡片中沒有其他開關。

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
