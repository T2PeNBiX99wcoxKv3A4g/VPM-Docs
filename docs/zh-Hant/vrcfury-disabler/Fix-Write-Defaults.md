# 禁用 Write Defaults 自動修正邏輯

**禁用 Write Defaults 自動修正邏輯** 是 VRCFury Disabler **Avatar 結構** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會掃描控制器是否混用 Write Defaults；發現異常時會跳出修正詢問，並把選定的 Write Defaults 策略套用到受管理圖層（明確設定時則套用到全部圖層）。

## 開啟開關後的行為

略過自動掃描、詢問與修正，且不會自動改動未受管理圖層；明確的 FixWriteDefaults 元件與 MMD 相容設定仍照自己的設定執行。

`Editor/Patches/FixWriteDefaultsPatch.cs`（`FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy`）作用於 `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy`。前綴只在特定條件下略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

混用問題可能保留，導致姿勢錯誤、數值卡住或 VRChat 警告；只有你自己掌控 Write Defaults 時才建議勾選。

## 適用時機

此卡片涵蓋 VRCFury 在建置時對 Avatar 套用的結構修正。關閉某項後會保留你製作的資料，因此建置結果可能與原生 VRCFury 不同。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_write_defaults` / `io.github.ykysnk.vrcfury-disabler.fix_write_defaults` |
| UI 卡片 | Avatar 結構 (`avatar`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixWriteDefaultsPatch.cs` |
| 修補類別 | `FixWriteDefaultsPatch.DetermineWriteDefaultsStrategy` |
| 目標 VRCFury 類別與方法 | `VF.Service.FixWriteDefaultsService.DetermineWriteDefaultsStrategy` |
| 修補類型 | 條件前綴略過 |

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
- [禁用修正無效圖層陣列邏輯](./Fix-Invalid-Layers.md)
- [禁用填補未設定可播放圖層邏輯](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白動畫邏輯](./Cleanup-Empty-Layers.md)
- [禁用修正控制器參數邏輯](./Fix-Bad-Controller-Params.md)
- [禁用重新命名重複控制器邏輯](./Unique-Controller-Names.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
