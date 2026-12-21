# 保留使用 Gesture 參數的圖層

**保留使用 Gesture 參數的圖層** 是 VRCFury Disabler **修正** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

FixGestureFxConflict 只檢查動畫剪輯的綁定類型（Muscle、AAP、FX），因此只操作 FX 屬性的 Gesture 圖層會被當成放錯位置的 FX 圖層並整段移到 FX，即使它的 transition、混合樹、狀態參數或 Parameter Driver 依賴 Gesture 控制器中宣告的參數。

## 開啟開關後的行為

移動前也會檢查圖層引用的所有參數；如果引用了 Gesture 控制器宣告的參數，就把圖層同時保留在 Gesture 與 FX，參數邏輯與行為保留在 Gesture，FX 綁定保留在 FX。

`Editor/Patches/FixMasksServicePatch.cs`（`FixMasksServicePatch.KeepGestureParameterLayers`）作用於 `VF.Service.FixMasksService.FixGestureFxConflict`。轉譯器改寫該方法的 IL，同時維持整體處理步驟不變。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

讀取或修改 Gesture 控制器參數的 Gesture 圖層可以繼續在 Gesture 正常運作，不會失去對參數的存取；真正只屬於 FX 的圖層仍照常移動，只有依賴 Gesture 宣告參數的圖層會同時保留在兩邊。

## 適用時機

此卡片包含會改變 VRCFury 邊界行為的邏輯修正與較窄的略過開關。建置結果可能與原生 VRCFury 不同，請仔細閱讀影響。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_gesture_parameter_layers` / `io.github.ykysnk.vrcfury-disabler.fix_gesture_parameter_layers` |
| UI 卡片 | 修正 (`fixes`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixMasksServicePatch.cs` |
| 修補類別 | `FixMasksServicePatch.KeepGestureParameterLayers` |
| 目標 VRCFury 類別與方法 | `VF.Service.FixMasksService.FixGestureFxConflict` |
| 修補類型 | 轉譯器 |

## 相關開關

同一卡片中的其他開關：

- [修正 Avatar 除錯雜湊重複](./Fix-Debug-HashSet.md)
- [修正 .dup. 選單資料夾解析](./Fix-Menu-Dup-Folder.md)
- [僅在使用 SPS 時移動 SPS 選單](./SPS-Menu-Move-Only-When-Used.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
