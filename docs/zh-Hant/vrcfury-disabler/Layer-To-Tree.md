# 禁用 Layer to Tree 最佳化邏輯

**禁用 Layer to Tree 最佳化邏輯** 是 VRCFury Disabler **控制器與動畫** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 的 Layer to Tree 最佳化工具會把受管理的 FX 圖層轉換成混合樹與直接混合樹，減少圖層數量與 Animator 開銷。

## 開啟開關後的行為

這些 FX 圖層會保持為獨立圖層。

`Editor/Patches/LayerToTreePatch.cs`（`LayerToTreePatch.SkipLayerToTree`）作用於 `VF.Service.LayerToTreeService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

畫面結果相同，但 FX 控制器的圖層會更多、檔案更大或執行較慢；適合需要檢查或參照原始圖層的情況。

## 適用時機

此卡片涵蓋 VRCFury 對控制器、參數、混合樹與選單的改寫方式。建置出的控制器或同步開銷可能與原生 VRCFury 不同。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `layer_to_tree` / `io.github.ykysnk.vrcfury-disabler.layer_to_tree` |
| UI 卡片 | 控制器與動畫 (`controllers`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/LayerToTreePatch.cs` |
| 修補類別 | `LayerToTreePatch.SkipLayerToTree` |
| 目標 VRCFury 類別與方法 | `VF.Service.LayerToTreeService.Apply` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用取消同步 AAP 參數邏輯](./Unsync-AAP-Parameters.md)
- [禁用取消同步 VRChat 全域參數邏輯](./Unsync-VRC-Globals.md)
- [禁用拆分本地同步驅動器邏輯](./Local-Synced-Drivers.md)
- [禁用扁平化動畫樹邏輯](./Flatten-Trees.md)
- [禁用加權 AAP 保護邏輯](./Fix-Partially-Weighted-Aaps.md)
- [禁用修正混合樹長度邏輯](./Fix-Tree-Length.md)
- [禁用填補空動作邏輯](./Fix-Empty-Motion.md)
- [禁用分離描述符 BlendShape 邏輯](./Separate-Descriptor-Blendshapes.md)
- [禁用解決 Action 衝突邏輯](./Action-Conflict-Resolver.md)
- [禁用解決追蹤衝突邏輯](./Tracking-Conflict-Resolver.md)
- [禁用選單排序與清理邏輯](./Finalize-Menu.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
