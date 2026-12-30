# 概觀

UI Toolkit Patches 是僅限編輯器的 VPM 套件，會以 UI Toolkit 檢視取代選定的 Unity IMGUI 編輯器，同時保留 Unity 本身的資料、動作與後備機制。它也新增選用的 Project 瀏覽器與 Console 重寫、UI Toolkit 內容選單／對話框，以及編輯器記憶體與效能工具。

設計用於 Unity 2022.3，並可與 Unity 原生編輯器並存：套件只覆寫繪製，因此套用、還原、復原與序列化仍由 Unity 處理。若修補遇到錯誤，會改為顯示原生 IMGUI 檢視。

## 包含內容

| 功能 | 作用 |
| --- | --- |
| [Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md) | 以 UI Toolkit 行為清單、標題列動作與內容選單取代 `AnimatorStateMachine` 目標的檢視器。 |
| [Prefab 覆寫視窗](./Prefab-Overrides-Window.md) | 以 UI Toolkit 覆寫樹與 Revert／Apply 動作取代 Unity 的 Prefab Overrides 彈出視窗。 |
| [Prefab 比較](./Prefab-Comparison.md) | 以可捲動的 UI Toolkit 檢視取代覆寫比較彈出視窗，並在其中裝載 UI Toolkit 與 IMGUI 元件編輯器。 |
| [Project 瀏覽器](./Project-Browser.md) | 選用重寫 Project 視窗，提供資料夾樹、搜尋、標記、標籤、徽章、快捷鍵、拖放與儲存的偏好設定。 |
| [Console 視窗](./Console-Window.md) | 選用重寫 Console，提供搜尋、合併重複日誌、可點擊檔案路徑、堆疊模式與可調整大小的詳細面板。 |
| [內容選單與對話框](./Context-Menus.md) | 選用以 UI Toolkit 取代 Unity 內容彈出選單與阻塞式 `EditorUtility` 對話框。 |
| [偏好設定](./Preferences.md) | 新增 **Preferences &gt; UI Toolkit Patches**，包含所有介面覆寫、Project 瀏覽器／Console 選項、搜尋與記憶體／效能工具，以及語言選擇器。 |

完整的進入點與動作清單請參見[功能一覽](./Features.md)；偏好設定請參見[偏好設定](./Preferences.md)。

多數介面覆寫預設啟用；Project 瀏覽器重寫、Console 重寫、UI Toolkit 內容選單與原生對話框取代則為選用。

## 需求

- Unity 2022.3 或更新版本。
- 僅限編輯器：套件新增編輯器檢視與修補，不會新增執行階段元件。
- 建議使用 ALCOM 或 VPM CLI 等 VPM 用戶端進行安裝。

## 相依套件

| 套件 | 原因 |
| --- | --- |
| `io.github.ykysnk.utils` | 修補使用的反射輔助工具、修補載入器基底類別、自訂對話框與編輯器輔助工具。 |
| `io.github.ykysnk.localization` | 在地化的選單項目、偏好設定標籤與語言選擇器。 |
