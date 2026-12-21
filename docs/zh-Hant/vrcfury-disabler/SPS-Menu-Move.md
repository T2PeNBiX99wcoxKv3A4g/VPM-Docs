# 禁用 SPS 選單搬移邏輯

**禁用 SPS 選單搬移邏輯** 是 VRCFury Disabler **選單、資源與物理** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會在每次 Avatar 建置時，即使你完全沒使用 SPS，也會把根目錄的 Holes、Sockets、SPS 選單搬移到 SPS 選單、用自己的圖示覆寫其圖示，並在存在舊版觸覺時加入 SPS Legacy Mode 開關。

## 開啟開關後的行為

這一整套 SPS 選單搬移與圖示覆寫都會略過。

`Editor/Patches/SpsMenuMovePatch.cs`（`SpsMenuMovePatch.SkipSpsMenuMove`）作用於 `VF.Service.SpsOptionsService.MoveMenus`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

你的 Holes／Sockets／SPS 資料夾與圖示都會保持原樣，無關的 Holes／Sockets 資料夾也不會被搬走；但如果你有使用 SPS，它產生的 Holes／Sockets 選單可能留在根目錄，Legacy Mode 開關也不會自動加入。

## 適用時機

此卡片涵蓋 VRCFury 在建置後的 Avatar 或場景中處理的選單、貼圖、音訊、物理、除錯輔助與 SPS 選單處理。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `sps_menu_move` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move` |
| UI 卡片 | 選單、資源與物理 (`assets`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/SpsMenuMovePatch.cs` |
| 修補類別 | `SpsMenuMovePatch.SkipSpsMenuMove` |
| 目標 VRCFury 類別與方法 | `VF.Service.SpsOptionsService.MoveMenus` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用啟用 PhysBone 動畫邏輯](./Fix-Animated-Physbones.md)
- [禁用修正粒子系統邏輯](./Fix-Particle-Systems.md)
- [禁用修正 Avatar 音訊邏輯](./Fix-Audio.md)
- [禁用選單圖示最佳化邏輯](./Fix-Menu-Icon-Textures.md)
- [禁用修正 Mipmap Streaming 邏輯](./Fix-Mipmap-Streaming.md)
- [禁用新增除錯參數邏輯](./Add-Debug-Parameter.md)
- [禁用隱藏新增 Gizmo 邏輯](./Hide-Annoying-Gizmos.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
