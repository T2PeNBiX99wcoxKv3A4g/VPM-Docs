# 最佳化依類型尋找元件

**最佳化依類型尋找元件** 是 VRCFury Disabler **最佳化** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VFGameObject.GetComponent(Type) 會呼叫 GetComponents(type) 並過濾整個陣列，以處理 null 或損壞的元件，因此每次查找都會配置一個暫存元件陣列；驗證、綁定檢查與播放模式掃描都會大量呼叫。

## 開啟開關後的行為

直接向 Unity 查詢 GameObject.GetComponent(type)，只有結果可疑或無效時才退回原本的過濾路徑。

`Editor/Patches/OptimizeGetComponentPatch.cs`（`OptimizeGetComponentPatch.GetComponent`）作用於 `VF.Utils.VFGameObject.GetComponent(Type)`。前綴以等價的最佳化實作取代原本實作。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

減少建置、Inspector 與播放模式啟動時的暫存陣列與 GC 壓力；回傳的元件相同，泛型 GetComponent&lt;T&gt; 的行為不變。

## 適用時機

此卡片包含效能最佳化開關。建置結果應與原生 VRCFury 一致；開啟後可減少建置時間、編輯器開銷或主控台噪音。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `optimize_get_component` / `io.github.ykysnk.vrcfury-disabler.optimize_get_component` |
| UI 卡片 | 最佳化 (`optimize`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/OptimizeGetComponentPatch.cs` |
| 修補類別 | `OptimizeGetComponentPatch.GetComponent` |
| 目標 VRCFury 類別與方法 | `VF.Utils.VFGameObject.GetComponent(Type)` |
| 修補類型 | 前綴快速取代 |

## 相關開關

同一卡片中的其他開關：

- [最佳化控制器名稱去重](./Optimize-Controller-Name-Dedup.md)
- [禁用動畫綁定報告](./Disable-Animation-Binding-Report.md)
- [最佳化進度更新](./Optimize-Progress-Updates.md)
- [最佳化著色器屬性快取](./Optimize-Shader-Property-Cache.md)
- [最佳化儲存前驗證](./Optimize-PreSave-Verifier.md)
- [最佳化選單路徑拆分](./Optimize-Menu-Path-Split.md)
- [最佳化產生資源檔名](./Optimize-Asset-Filename.md)
- [最佳化 Gizmo 選擇更新](./Optimize-Gizmo-Selection.md)
- [最佳化 BlendShape 名稱清單](./Optimize-Blendshape-Names.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
