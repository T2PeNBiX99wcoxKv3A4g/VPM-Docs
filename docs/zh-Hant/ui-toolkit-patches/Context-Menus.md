# 內容選單與對話框

偏好設定中有兩個選用開關可進一步以 UI Toolkit 取代 Unity 原生介面：**Use UI Toolkit Context Menus** 與 **Override Native Unity Dialogs**。兩者預設皆關閉。

![具分區、子選單與停用項目的 UI Toolkit 內容選單](/ui-toolkit-patches/context-menu.png)

## UI Toolkit 內容選單

開啟 **Use UI Toolkit Context Menus** 後，Unity `GenericMenu` 彈出選單、選單路徑內容彈出選單與自訂 `DisplayCustomMenu` 彈出選單會替換為 UI Toolkit 選單視窗。

- 子選單在各自彈出視窗中開啟，不會留下空白背景。
- 選單項目保留圖示、勾選狀態、啟用／停用狀態、快捷鍵與分隔線。
- 分隔線會依選單項目優先順序群組自動加入，對應 Unity 原生選單分組。
- 滑過子選單父項目會開啟子選單，移開游標則關閉。按 `Escape` 或點擊外部會以短暫關閉動畫關閉整串選單。
- 彈出視窗以 USS 淡入／滑入動畫開啟。

原生物件內容選單與 Unity 主選單列下拉選單不受影響，維持 Unity 原生介面。

## Unity 原生對話框

開啟 **Override Native Unity Dialogs** 後，`EditorUtility.DisplayDialog` 與 `EditorUtility.DisplayDialogComplex` 會替換為阻塞式自訂 UI Toolkit 對話框。對話框顯示標題、訊息及相同的主要、次要與取消按鈕，並回傳與原生呼叫相同的結果（`true`／`false` 或複雜對話框的選項索引）。

關閉此選項或無法建立替代對話框時，會改為顯示 Unity 原生對話框。

兩個開關與其儲存的 `EditorPrefs` 鍵請參見[偏好設定](./Preferences.md)。
