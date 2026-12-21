# 重新載入

139 個開關中有 83 個標記為 `RequiresReload = true`：**自動升級與鉤子** 卡片中的 80 個逐鉤子開關，以及 `sane_unity_settings`、`playmode_settings` 和 `keep_editoronly_longer`。其餘 56 個開關在修補載入器重新同步後立即生效，不會顯示紅色提示或觸發橫幅。

![Reload banner](/vrcfury-disabler/reload-banner.png)

## 為什麼這些開關需要重新載入

80 個逐鉤子開關控制 VRCFury 自行安裝的鉤子。其中 78 個由 `VFInitFilterPatch` 修補 `VF.Hooks.VFInitHook.IsValid`，使其對所選鉤子類別回傳 `false`。VRCFury 在腳本載入時初始化鉤子並呼叫 `IsValid`，因此這項判斷只會在重新載入腳本時被讀取。其餘兩個逐鉤子開關直接修補 `AudioLinkPlayModeRefreshHook.Process` 與 `FixParallelImportSettingsHook.Init`，但介面仍將它們標記為 `RequiresReload`，因為鉤子是在載入時初始化的。三個啟動開關（`sane_unity_settings`、`playmode_settings`、`keep_editoronly_longer`）修補的是在編輯器啟動或腳本載入時執行的 VRCFury 鉤子，因此同樣需要重新載入。

其餘開關修補的是每次執行時都會查找的 VRCFury 建置步驟、服務或編輯器方法；共用的 `Loader` 會在設定變更時立即重新套用修補，因此無需重新載入腳本即可生效。

## 待重新載入的偵測

`VRCFuryDisablerSettings` 為需要重新載入的開關保留網域載入時的基準值：

1. 首次存取設定時（或首次呼叫 `Set` / `SetMany` 時），`EnsureReloadBaseline()` 將所有 `RequiresReload = true` 開關目前的 `EditorPrefs` 值記錄到 `_reloadBaseline`，並將 `_hasPendingReload` 設為 `false`。
2. 每次 `Set` 或 `SetMany` 都會寫入 `EditorPrefs`、觸發 `Changed`，並呼叫 `UpdatePendingReload()`。`UpdatePendingReload()` 將每個需要重新載入開關目前的 `EditorPrefs` 值與基準值比較。只要有一個不同，`_hasPendingReload` 就變成 `true` 並觸發 `PendingReloadChanged`；如果全部恢復一致，則變成 `false` 並再次觸發事件。
3. `HasPendingReload` 在讀取時也會按需執行同樣的比較，因此即使事件尚未到達也始終是最新狀態。

## 重新載入橫幅

當 `HasPendingReload` 為 true 時，視窗與 Preferences 頁面的頂部免責聲明下方都會出現紅色橫幅（`reloadBar`，帶紅色調背景與邊框），其中包含：

- 在地化訊息 `label.vrcfury_disabler.reload_pending`（「有需要重新載入腳本才能套用的變更。」）。
- 呼叫 `EditorUtility.RequestScriptReload()` 的 **重新載入腳本** 按鈕（`label.vrcfury_disabler.reload_scripts`）。

兩個檢視都訂閱 `PendingReloadChanged`，並在附加、分離與設定變更時重新整理橫幅（`DisplayStyle.Flex` 或 `DisplayStyle.None`），因此兩個入口中的橫幅會同時出現與消失。

## 不重新載入就清除橫幅

由於待重載狀態是與網域載入時基準值的比較，將需要重新載入的開關切回腳本最後一次載入時的值即可立即清除橫幅。例如，開啟某個鉤子開關後在重新載入之前又將其關閉，值會與基準值一致，不需要重新載入。只要還有其他需要重新載入的開關與基準值不同，切換另一個開關不會清除橫幅。

## 透過重新載入清除橫幅

手動重新載入腳本（**重新載入腳本** 按鈕，或任何導致網域重新載入的腳本修改或操作）會重建靜態狀態：下次存取設定時會從目前的 `EditorPrefs` 值擷取新的基準值，`_hasPendingReload` 從 `false` 開始，VRCFury 的鉤子初始化會使用新的開關值執行。之後橫幅會保持隱藏，直到再次變更需要重新載入的開關。

## 相關頁面

- [概述](./Overview.md)
- [安裝](./Installation.md)
- [介面](./Interface.md)
