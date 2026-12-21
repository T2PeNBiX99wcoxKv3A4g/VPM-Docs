# 僅在使用 SPS 時移動 SPS 選單

**僅在使用 SPS 時移動 SPS 選單** 是 VRCFury Disabler **修正** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

SpsOptionsService.MoveMenus 會在每次建置 Avatar 時執行；即使 Avatar 沒有 VRCFury SPS Plug、Socket 或 SPS Options 元件，也會把根目錄的 Holes、Sockets、SPS 選單移到 SPS 選單並覆寫 SPS 圖示。

## 開啟開關後的行為

只有 Avatar 上沒有 VRCFuryHapticPlug、VRCFuryHapticSocket 或 SPS Options 功能時才略過選單移動與圖示設定；實際使用 SPS 的建置仍保留正常的選單移動與 Legacy Mode 行為。

`Editor/Patches/SpsMenuMovePatch.cs`（`SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed`）作用於 `VF.Service.SpsOptionsService.MoveMenus`。前綴只在特定條件下略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

未使用 SPS 的 Avatar 不會被動到無關的 Holes/Sockets/SPS 選單和圖示；包含 SPS 元件的 Avatar 仍會照常產生並移動選單。

## 適用時機

此卡片包含會改變 VRCFury 邊界行為的邏輯修正與較窄的略過開關。建置結果可能與原生 VRCFury 不同，請仔細閱讀影響。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `sps_menu_move_only_when_used` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move_only_when_used` |
| UI 卡片 | 修正 (`fixes`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/SpsMenuMovePatch.cs` |
| 修補類別 | `SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed` |
| 目標 VRCFury 類別與方法 | `VF.Service.SpsOptionsService.MoveMenus` |
| 修補類型 | 條件前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [保留使用 Gesture 參數的圖層](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 除錯雜湊重複](./Fix-Debug-HashSet.md)
- [修正 .dup. 選單資料夾解析](./Fix-Menu-Dup-Folder.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
