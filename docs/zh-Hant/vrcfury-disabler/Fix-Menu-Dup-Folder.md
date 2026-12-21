# 修正 .dup. 選單資料夾解析

**修正 .dup. 選單資料夾解析** 是 VRCFury Disabler **修正** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會把任何包含 .dup. 的選單資料夾名稱都當成重複資料夾索引，因此像 Gear.dup.Backup 這種普通名稱會拋出 FormatException，A.dup.-1 這種負數後接會拋出 IndexOutOfRangeException，導致建置中斷。

## 開啟開關後的行為

只有 .dup. 後面接非負整數時才視為重複語法，其他名稱一律當作一般資料夾名稱。

`Editor/Patches/MenuManagerPatch.cs`（`MenuManagerPatch.GetSubmenu`）作用於 `VF.Utils.MenuManager.GetSubmenu`。轉譯器改寫該方法的 IL，同時維持整體處理步驟不變。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

含 .dup. 的一般路徑不再崩潰，而合法的 .dup.0／.dup.1 重複語法仍與原本完全一樣。

## 適用時機

此卡片包含會改變 VRCFury 邊界行為的邏輯修正與較窄的略過開關。建置結果可能與原生 VRCFury 不同，請仔細閱讀影響。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_menu_dup_folder` / `io.github.ykysnk.vrcfury-disabler.fix_menu_dup_folder` |
| UI 卡片 | 修正 (`fixes`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/MenuManagerPatch.cs` |
| 修補類別 | `MenuManagerPatch.GetSubmenu` |
| 目標 VRCFury 類別與方法 | `VF.Utils.MenuManager.GetSubmenu` |
| 修補類型 | 轉譯器 |

## 相關開關

同一卡片中的其他開關：

- [保留使用 Gesture 參數的圖層](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 除錯雜湊重複](./Fix-Debug-HashSet.md)
- [僅在使用 SPS 時移動 SPS 選單](./SPS-Menu-Move-Only-When-Used.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
