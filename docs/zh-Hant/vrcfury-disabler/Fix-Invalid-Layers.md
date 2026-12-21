# 禁用修正無效圖層陣列邏輯

**禁用修正無效圖層陣列邏輯** 是 VRCFury Disabler **Avatar 結構** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會修好 Avatar 描述符動畫圖層陣列中的 null 項目，並移除重複的 FX 圖層槽位，讓 SDK 能安全讀取。

## 開啟開關後的行為

這些陣列保持原樣。

`Editor/Patches/FixInvalidLayersPatch.cs`（`FixInvalidLayersPatch.SkipFixInvalidLayers`）作用於 `VF.Service.FixDoubleFxService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

如果有 null 圖層槽位或重複的 FX 槽位，可能導致 SDK 報錯或動畫重複套用，需要你自行清理描述符上的圖層清單。

## 適用時機

此卡片涵蓋 VRCFury 在建置時對 Avatar 套用的結構修正。關閉某項後會保留你製作的資料，因此建置結果可能與原生 VRCFury 不同。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_invalid_layers` / `io.github.ykysnk.vrcfury-disabler.fix_invalid_layers` |
| UI 卡片 | Avatar 結構 (`avatar`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixInvalidLayersPatch.cs` |
| 修補類別 | `FixInvalidLayersPatch.SkipFixInvalidLayers` |
| 目標 VRCFury 類別與方法 | `VF.Service.FixDoubleFxService.Apply` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用 Gesture/FX 圖層搬移邏輯](./Gesture-FX-Layer-Move.md)
- [禁用遮罩與基礎圖層自動修正邏輯](./Mask-Base-Fix.md)
- [禁用物件自動重新命名邏輯](./Animation-Safe-Rename.md)
- [禁用 Prefab 覆寫還原邏輯](./Prefab-Override-Revert.md)
- [禁用移除多餘 Avatar 邏輯](./Remove-Extra-Descriptors.md)
- [禁用 Animator 自動新增/修正邏輯](./Fix-Invalid-Animator.md)
- [禁用移除預設 Additive 邏輯](./Remove-Default-Controllers.md)
- [禁用修正人形髖部邏輯](./Fix-Humanoid-Hips.md)
- [禁用填補未設定可播放圖層邏輯](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白動畫邏輯](./Cleanup-Empty-Layers.md)
- [禁用 Write Defaults 自動修正邏輯](./Fix-Write-Defaults.md)
- [禁用修正控制器參數邏輯](./Fix-Bad-Controller-Params.md)
- [禁用重新命名重複控制器邏輯](./Unique-Controller-Names.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
