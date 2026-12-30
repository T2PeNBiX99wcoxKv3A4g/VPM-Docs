# 功能一覽

本頁列出 UI Toolkit Patches 取代的主要檢視與各檢視可用動作。詳細內容、選項與截圖請參見各連結頁面。

## Animator 狀態機檢視器

進入點：在 Animator 視窗選取單一 `AnimatorStateMachine`（例如圖層或子狀態機）。參見 [Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md)。

- 具摺疊區、圖示、記住展開狀態的 UI Toolkit 行為清單，以及 **?**、預設集與 **⋮** 標題列按鈕。
- **Add Behaviour** 按鈕使用 Unity 原生行為選擇器。
- UI Toolkit 元件內容（`CreateInspectorGUI()` 或 `IEmbeddedInspector`），以及 `IMGUIContainer` 中的 IMGUI 後備。
- 有轉換編輯器時顯示於頂端。
- 行為內容選單動作：Edit Script、Reset、Save changes in PlayMode、Remove、Move Up、Move Down、Copy、Paste Behaviour As New 與 Paste Behaviour Values。
- 行為變更或編輯器失效時重新整理；發生錯誤時自動退回原生檢視器。

## Prefab 覆寫視窗與 Prefab 比較

進入點：開啟 Prefab 實例的 Overrides 選單，再選取一列以開啟比較。參見 [Prefab 覆寫視窗](./Prefab-Overrides-Window.md)與 [Prefab 比較](./Prefab-Comparison.md)。

- 含 Prefab 實例與內容、警告框及尚未使用覆寫按鈕的標題列。
- 具圖示、多選與保留展開／選取列的覆寫樹。
- Revert All、Apply All、Revert Selected 與 Apply Selected。
- 比較彈出視窗含 Prefab Source 與 Override 欄、Revert 與 Apply 下拉選單、UI Toolkit 或 IMGUI 元件內容，以及保留的屬性內容選單。
- Escape 關閉彈出視窗；點擊單列開啟比較，多選或無選取時隱藏。

## Project 瀏覽器

進入點：在[偏好設定](./Preferences.md)啟用 **重寫 Project 瀏覽器（試驗）**。參見 [Project 瀏覽器](./Project-Browser.md)。

- 含 Favorites、Tags、Assets 與 Packages 的資料夾樹，以及路徑導覽。
- 搜尋範圍、類型／標籤／記錄篩選、儲存搜尋與隱藏套件切換。
- 清單／樹狀與網格檢視，具獨立圖示大小、子資產、非同步預覽與 **Ctrl + 滑鼠滾輪**縮放。
- Asset Markers、Project Tags、資料夾內容疊加、自訂圖示疊加、Prefab／材質徽章、階級線與 Unitypackage 高亮。
- 就地重新命名、Create 選單、拖放移動／複製／匯入、原生內容選單、鍵盤快捷鍵與擴充回呼。

## Console 視窗

進入點：在[偏好設定](./Preferences.md)啟用 **重寫 Console 視窗**。參見 [Console 視窗](./Console-Window.md)。

- 工具列含 Clear 下拉選單、Collapse、Error Pause、Editor／玩家下拉選單、Settings 選單、搜尋與嚴重程度計數器。
- 日誌清單含嚴重程度圖示、合併重複數量氣泡、時間戳、可設定行數限制，並依最後發生時間排序。
- 可調整大小的詳細面板含 Copy Log、Open Source、自動換行、可複製文字與可點擊檔案連結。
- 內容選單、鍵盤選取／快捷鍵、堆疊削減模式（None、Strip、Move hidden frames to end）與字體大小設定。

## 內容選單與對話框

進入點：在[偏好設定](./Preferences.md)開啟 **Use UI Toolkit Context Menus** 或 **Override Native Unity Dialogs**。參見 [內容選單與對話框](./Context-Menus.md)。

- 以 UI Toolkit 取代 `GenericMenu`、選單路徑彈出選單與自訂選單，支援子選單、分隔線、快捷鍵、勾選／停用狀態及開關動畫。
- 以 UI Toolkit 阻塞式對話框取代 `EditorUtility.DisplayDialog` 與 `DisplayDialogComplex`。
- 原生物件內容選單與主選單列不會被取代。

## 偏好設定與編輯器工具

進入點：Windows 的 **Edit &gt; Preferences &gt; UI Toolkit Patches** 或 macOS 的 **Unity &gt; Preferences &gt; UI Toolkit Patches**。參見[偏好設定](./Preferences.md)。

- Animator、Prefab 覆寫、原生對話框與內容選單的介面覆寫開關。
- Project 瀏覽器與 Console 區塊及其重寫與選項。
- 專案與搜尋工具：加速物件選擇器、Asset Previewer 重繪修正、Unity Search 索引與資料夾分數修正。
- 記憶體與自動清理：自動／手動未使用資源清理、清理間隔、記憶體壓力閾值與 Windows 工作集裁剪。
- 編輯器效能：Modular Avatar 骨架鎖定與 NDMF 屬性監視器節流、編輯器更新頻率限制、Asset Import Worker 數量、lilEditorToolbox 多邊形計數器與 Mochie Shader Upgrader 最佳化。
