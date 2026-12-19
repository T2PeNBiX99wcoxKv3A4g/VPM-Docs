# 功能一覽

本頁列出由 UI Toolkit Patches 替換的檢視，以及各檢視中可用的動作。

## Animator 狀態機檢視器

進入點：在 Animator 視窗中選取單一 `AnimatorStateMachine`（例如圖層或子狀態機）。

- UI Toolkit 行為清單，包含摺疊區、圖示、記住的展開狀態，以及 **?**、預設集與 **⋮** 標題按鈕。
- **Add Behaviour** 按鈕，使用 Unity 原生的行為選擇器。
- UI Toolkit 元件內容（`CreateInspectorGUI()` 或 `IEmbeddedInspector`），以及 `IMGUIContainer` 內的 IMGUI 後備機制。
- 有原生轉換編輯器時顯示在頂端。
- 行為右鍵選單動作：Edit Script、Reset、Save changes in PlayMode、Remove、Move Up、Move Down、Copy、Paste Behaviour As New 與 Paste Behaviour Values。
- 行為變更或編輯器失效時重新整理；發生錯誤時自動後備到原生檢視器。

## Prefab 覆寫視窗

進入點：在檢視器中為 Prefab 實例開啟 Overrides 選單。

- 標題列含 Prefab 實例與內容、警告說明方塊，以及未使用覆寫按鈕。
- 覆寫樹含圖示與疊加圖示、多選，並保留展開與選取的列。
- Revert All、Apply All、Revert Selected 與 Apply Selected 動作。
- Escape 關閉彈出視窗。
- 點擊一列會開啟比較彈出視窗；選取多列或未選取時會隱藏它。

## Prefab 比較

進入點：在 Prefab 覆寫視窗中選取單一列。

- Prefab Source（唯讀）與 Override（可編輯）欄；新增或移除的物件會顯示單一 Added 或 Removed 欄。
- Revert 與 Apply 下拉選單；Apply 使用 Unity 的 `HandleApplyMenuItems` 目標。
- 包裝在元件摺疊區中的 UI Toolkit 元件內容，以及 `IMGUIContainer` 內的 IMGUI 後備機制。
- 保留的屬性右鍵選單（Copy Property Path、Apply to Prefab、Revert、Copy、Paste）。
- 垂直捲動，可見高度上限為 800 點（較矮螢幕上更小）。
- 編輯覆寫時自動重新整理所屬的 Prefab 覆寫視窗。

## 偏好設定

進入點：Windows 的 **Edit &gt; Preferences &gt; UI Toolkit Patches** 或 macOS 的 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

- 切換 **覆寫 Animator 狀態機檢視器**。
- 切換 **覆寫 Prefab 覆寫視窗**。
- 英文、日文、簡體中文與繁體中文的語言選擇器。

參見[偏好設定](./Preferences.md)以取得 `EditorPrefs` 鍵與預設值。
