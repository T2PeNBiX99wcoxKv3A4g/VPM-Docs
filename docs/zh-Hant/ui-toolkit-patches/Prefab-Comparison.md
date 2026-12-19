# Prefab 比較

在 [Prefab 覆寫視窗](./Prefab-Overrides-Window.md)中選取單一覆寫會開啟比較彈出視窗。它使用 UI Toolkit 並排顯示 Prefab 來源與覆寫側，並保留 Unity 原生的屬性編輯器、右鍵選單與套用目標。

![Prefab 比較彈出視窗](/ui-toolkit-patches/prefab-comparison.png)

## 標題列與動作

- 左欄是 **Prefab Source** 且唯讀；右欄是 **Override** 且可編輯。
- 對於新增或移除的物件，會改為顯示單一 **Added** 或 **Removed** 欄。
- **Revert** 會還原目前的覆寫並關閉彈出視窗。
- **Apply** 會開啟 UI Toolkit 下拉選單，提供與 Unity 原生選單相同的套用目標；當覆寫無法套用時，**Apply** 會停用。
- 選取的修改已不存在時，會顯示 **No Overrides**。

## 元件編輯器

每一側都會自動選擇其元件檢視：

- 提供 UI Toolkit 檢視器的編輯器（`CreateInspectorGUI()` 或套件的 `IEmbeddedInspector`）會以 UI Toolkit 呈現在附有元件圖示與標題的摺疊區中。
- GameObject 與僅限 IMGUI 的編輯器（包括 `GenericInspector`）會裝載於 `IMGUIContainer`，並設定 Unity 的比較模式與停用狀態。

![IMGUI 元件比較](/ui-toolkit-patches/prefab-comparison-imgui.png)

兩種路徑都會保留 Unity 原生的屬性右鍵選單，例如 **Copy Property Path**、**Apply to Prefab**、**Revert**、**Copy** 與 **Paste**，而覆寫側的編輯會將所屬視窗標記為需要重新整理。

## 高度與捲動

彈出視窗高度會跟隨測量出的內容高度，上限為 `min(contentHeight, clamp(screenHeight - 160, 240, 800))` 點。高於可見彈出視窗的內容會放入垂直 `ScrollView`，因此較長的元件檢視器仍可使用且標題會保持可見。內容主體會等待 IMGUI 編輯器完成測量後才調整彈出視窗大小，避免開啟彈出視窗時閃現高面板。

## 後備機制

若無法建立比較檢視，會顯示 Unity 原生的比較彈出視窗。在[偏好設定](./Preferences.md)中關閉 **覆寫 Prefab 覆寫視窗** 會還原原生視窗與比較彈出視窗。
