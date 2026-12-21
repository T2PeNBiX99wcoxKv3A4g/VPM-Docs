# 最佳化著色器屬性快取

**最佳化著色器屬性快取** 是 VRCFury Disabler **最佳化** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 只要有任何資源被匯入（即使是紋理、模型或腳本）就會清空整個著色器屬性快取，讓所有用到的著色器重新建立屬性表（對 Poiyomi 等有數千個屬性的著色器特別耗時）；刪除或移動著色器則不會處理。

## 開啟開關後的行為

只有匯入、移動或刪除的路徑屬於著色器相關檔（.shader、.hlsl、.hlslinc、.cginc、.shadergraph、.shadersubgraph、.compute）時才會清空快取。

`Editor/Patches/OptimizeShaderPropertyCachePatch.cs`（`OptimizeShaderPropertyCachePatch.OnPostprocessAllAssets`）作用於 `VF.Utils.ShaderExtensions.ShaderAssetPostprocessor.OnPostprocessAllAssets`。前綴先過濾輸入，再讓原本方法執行。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

一般編輯與無關資源匯入時大幅減少快取重建，而著色器變更仍會正確讓快取失效；輸出與著色器查詢結果不變。

## 適用時機

此卡片包含效能最佳化開關。建置結果應與原生 VRCFury 一致；開啟後可減少建置時間、編輯器開銷或主控台噪音。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `optimize_shader_property_cache` / `io.github.ykysnk.vrcfury-disabler.optimize_shader_property_cache` |
| UI 卡片 | 最佳化 (`optimize`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/OptimizeShaderPropertyCachePatch.cs` |
| 修補類別 | `OptimizeShaderPropertyCachePatch.OnPostprocessAllAssets` |
| 目標 VRCFury 類別與方法 | `VF.Utils.ShaderExtensions.ShaderAssetPostprocessor.OnPostprocessAllAssets` |
| 修補類型 | 前綴輸入過濾 |

## 相關開關

同一卡片中的其他開關：

- [最佳化控制器名稱去重](./Optimize-Controller-Name-Dedup.md)
- [禁用動畫綁定報告](./Disable-Animation-Binding-Report.md)
- [最佳化進度更新](./Optimize-Progress-Updates.md)
- [最佳化依類型尋找元件](./Optimize-Get-Component.md)
- [最佳化儲存前驗證](./Optimize-PreSave-Verifier.md)
- [最佳化選單路徑拆分](./Optimize-Menu-Path-Split.md)
- [最佳化產生資源檔名](./Optimize-Asset-Filename.md)
- [最佳化 Gizmo 選擇更新](./Optimize-Gizmo-Selection.md)
- [最佳化 BlendShape 名稱清單](./Optimize-Blendshape-Names.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
