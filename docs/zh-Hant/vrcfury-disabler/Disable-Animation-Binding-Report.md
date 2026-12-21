# 禁用動畫綁定報告

**禁用動畫綁定報告** 是 VRCFury Disabler **最佳化** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

在編輯器建置時（正式上傳時不會執行），VRCFury 會掃描所有控制器、狀態、剪輯與執行期驅動器，在被動畫驅動的物件上新增 VRCFuryDebugInfo 元件，並寫入綁定變更加速建置報告。

## 開啟開關後的行為

這些收集、記錄、新增除錯元件與寫入報告的動作全部略過。

`Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs`（`AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording`）作用於 `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

編輯器／測試建置會變快，物件上也不會多出除錯元件；Inspector 裡的「什麼在驅動這個物件」除錯資訊與建置報告對應段落不再產生，但建置出的 Avatar 與 VRChat 上傳不受影響。

## 適用時機

此卡片包含效能最佳化開關。建置結果應與原生 VRCFury 一致；開啟後可減少建置時間、編輯器開銷或主控台噪音。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `disable_animation_binding_report` / `io.github.ykysnk.vrcfury-disabler.disable_animation_binding_report` |
| UI 卡片 | 最佳化 (`optimize`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs` |
| 修補類別 | `AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording` |
| 目標 VRCFury 類別與方法 | `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [最佳化控制器名稱去重](./Optimize-Controller-Name-Dedup.md)
- [最佳化進度更新](./Optimize-Progress-Updates.md)
- [最佳化依類型尋找元件](./Optimize-Get-Component.md)
- [最佳化著色器屬性快取](./Optimize-Shader-Property-Cache.md)
- [最佳化儲存前驗證](./Optimize-PreSave-Verifier.md)
- [最佳化選單路徑拆分](./Optimize-Menu-Path-Split.md)
- [最佳化產生資源檔名](./Optimize-Asset-Filename.md)
- [最佳化 Gizmo 選擇更新](./Optimize-Gizmo-Selection.md)
- [最佳化 BlendShape 名稱清單](./Optimize-Blendshape-Names.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
