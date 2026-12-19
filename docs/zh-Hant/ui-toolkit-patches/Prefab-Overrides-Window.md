# Prefab 覆寫視窗

Prefab 覆寫彈出視窗以 UI Toolkit 繪製，而覆寫樹、選取與動作仍由 Unity 的 Prefab Overrides 視窗擁有。

![Prefab 覆寫視窗](/ui-toolkit-patches/prefab-overrides-window.png)

## 標題列

標題列顯示覆寫標題、覆寫所屬的 Prefab 實例，以及場景或 Prefab 內容。當實例無法套用時，標題會變成 **Review or Revert Overrides**，且 Apply 按鈕會停用。

## 覆寫樹

樹狀清單列出選取的 Prefab 實例、其變更的物件與元件，以及巢狀覆寫：

- 圖示與疊加圖示會區分物件、已移除與新增的元件。
- 選取單一覆寫列會在該列旁開啟 [Prefab 比較](./Prefab-Comparison.md)彈出視窗。
- 選取多列會將動作按鈕切換為 **Revert Selected** 與 **Apply Selected**。
- 動作後視窗重新整理時，會還原摺疊的節點與選取。

## 動作與狀態

- **Revert All** 還原實例上的每個覆寫；**Apply All** 將適用的覆寫套用到來源 Prefab。
- **Revert Selected** 與 **Apply Selected** 作用於選取的覆寫。
- **Unused overrides** 開啟 Unity 的未使用覆寫彈出視窗；移除未使用的覆寫會重新整理樹狀清單。
- 沒有內容可顯示時，視窗會顯示 **No overrides**、多個選取 Prefab 的訊息，或 Unity 針對無效指令碼、遺失的 SerializeReference 類型、模型 Prefab 與不可變 Prefab 的警告說明方塊。
- 彈出視窗取得焦點時按下 **Escape** 可將其關閉。

## 後備機制

建立檢視時若發生例外，會使用原生 IMGUI Prefab 覆寫視窗。在[偏好設定](./Preferences.md)中關閉 **覆寫 Prefab 覆寫視窗** 會將此視窗與比較彈出視窗都還原為 Unity 的原生實作。
