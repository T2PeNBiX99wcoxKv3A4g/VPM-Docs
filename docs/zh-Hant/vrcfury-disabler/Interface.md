# 介面

VRCFury Disabler 在兩個入口之間共用同一套介面：

- **Tools &gt; VRCFury Disabler** 開啟獨立視窗（`VRCFuryDisablerWindow`，選單優先度 1300，最小尺寸 460 × 360）。由於視窗分頁已顯示在地化標題與圖示，檢視內的標題列標題會被隱藏。
- **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS 上為 **Unity &gt; Preferences &gt; VRCFury Disabler**）在 Unity Preferences 中以依使用者的 `SettingsProvider` 顯示同一檢視，搜尋關鍵字為 VRCFury、Disabler、Progress、Window。在 Preferences 中會顯示標題列標題與圖示。

兩個入口建置同一個檢視（`VRCFuryDisablerView.Create`）並保持同步：變更開關會寫入 `EditorPrefs`、觸發 `VRCFuryDisablerSettings.Changed`，所有開啟的檢視會透過 `SetValueWithoutNotify` 同步該值。檢視在分離時取消訂閱，在重新附加時重新同步所有開關。

![VRCFury Disabler window](/vrcfury-disabler/window-overview.png)

## 標題列與語言選擇器

- 在 Preferences 頁面中，標題列顯示 VRCFury Disabler 圖示（24 px）與標題；兩個入口的右側（`languageSlot`）都有語言選擇器。
- 語言選擇器來自 `io.github.ykysnk.localization`（`CreateLanguagePicker()`），可在英文（`en-US`）、日文（`ja-JP`）、簡體中文（`zh-Hans`）與繁體中文（`zh-Hant`）之間立即切換介面文字。選單路徑 **Tools &gt; VRCFury Disabler** 與 Preferences 路徑維持英文。
- 視窗與 Preferences 的標題透過 `label.vrcfury_disabler.window_title` 在地化，並隨語言切換更新。

## 頂部免責聲明

標題列下方有一則唯讀通知，顯示在地化的 `label.vrcfury_disabler.intro_notice` 文字：如果使用並開啟了 VRCFury Disabler 的任意功能，請不要向 VRCFury 官方維護者回報問題；回報前請關閉所有功能；所有功能都可以關閉。它始終可見並隨語言在地化。

## 卡片與分組操作

免責聲明下方依 `GroupOrder` 排列七張卡片：**進度視窗**（`window`）、**最佳化**（`optimize`）、**修正**（`fixes`）、**Avatar 結構**（`avatar`）、**控制器與動畫**（`controllers`）、**選單、資源與物理**（`assets`）和 **自動升級與鉤子**（`hooks`）。每張卡片的標題列左側是在地化分組名，右上角是兩個按鈕：

- **全選**（`label.vrcfury_disabler.select_all`）：開啟該卡片中的所有開關。
- **全不選**（`label.vrcfury_disabler.deselect_all`）：關閉該卡片中的所有開關。

每個按鈕對該卡片呼叫一次 `VRCFuryDisablerSettings.SetMany(groupIds, true/false)`，然後呼叫一次 `Loader.SyncWithSettings()`，因此整張卡片透過一次設定變更與一次修補重載完成更新。

![Category header actions](/vrcfury-disabler/group-actions.png)

**自動升級與鉤子** 卡片包含 90 個開關：先是 10 個通用開關，再依 `VRCFuryDisablerSettings.Toggles` 定義的順序排列 80 個逐鉤子開關，每個都帶有紅色重新載入提示。

![Hooks card](/vrcfury-disabler/hooks-section.png)

## 開關列

每個開關列顯示：

1. 一個核取方塊及其後的在地化開關名稱。核取方塊繪製在標籤之前；其值透過 `SetValueWithoutNotify` 從 `EditorPrefs` 載入，因此建置介面時不會觸發變更事件。
2. 核取方塊與標籤下方的三行說明，由 `...:tooltip` 字串依 `\n` 拆分產生。三行含義始終一致：
   - **預設：** VRCFury 原本的行為。
   - **勾選後：** 開啟開關後會發生什麼。
   - **影響：** 實際後果或風險；這一行顯示為黃色（`vrcf-disabler-toggle-impact`）。
3. 對於 `RequiresReload = true` 的 83 個開關，說明下方還有一行紅色提示：「需要重新載入腳本後才會生效。」（`label.vrcfury_disabler.requires_reload`，CSS 類別 `vrcf-disabler-toggle-reload`）。重新載入的文字刻意不放入三行提示中。

變更核取方塊會呼叫 `VRCFuryDisablerSettings.Set(id, value)`，隨後呼叫 `Loader.SyncWithSettings()`。載入器會移除它擁有的所有修補（`harmony.UnpatchAll(harmony.Id)`），並只重新執行開關已開啟的修補群組，因此所有開關關閉時本套件擁有 0 個 Harmony 修補，關閉開關即可恢復 VRCFury 的原本行為。

## 相關頁面

- [概述](./Overview.md)
- [安裝](./Installation.md)
- [重新載入](./Reloading.md)
