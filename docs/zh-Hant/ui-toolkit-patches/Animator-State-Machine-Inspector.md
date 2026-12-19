# Animator 狀態機檢視器

當選取單一 `AnimatorStateMachine` 時，Unity 的 Animator 狀態機檢視器會替換為 UI Toolkit 檢視。此檢視保留 Unity 本身的狀態機資料與轉換編輯器；只有檢視器的繪製會被替換。

![Animator 狀態機檢視器](/ui-toolkit-patches/animator-state-machine-inspector.png)

## 行為清單

選取圖層或子狀態機時，其行為會顯示為摺疊區：

- 每個摺疊區使用行為的標題與指令碼圖示。展開狀態會透過 Unity 的檢視器展開狀態記住。
- 當行為有指令碼說明頁面時，**?** 按鈕會開啟它。
- 當目標支援預設集時，預設集按鈕會開啟 Unity 的預設集選擇器。
- **⋮** 按鈕會開啟行為的右鍵選單；在標題上按右鍵也會開啟相同選單。
- **Add Behaviour** 會為選取的狀態機開啟 Unity 原生的行為選擇器。
- 狀態機有轉換編輯器時，它會顯示在檢視頂端並使用自己的編輯器。

## 行為檢視器內容

每個行為內容會自動選擇：

1. 若行為編輯器實作套件的 `IEmbeddedInspector` 介面，則使用其 UI Toolkit 檢視。
2. 否則，若行為編輯器的 `CreateInspectorGUI()` 傳回 UI Toolkit 元素，則直接顯示該元素。
3. 若兩者皆未傳回 UI Toolkit 檢視，行為本身的 `OnInspectorGUI()` 會裝載於 `IMGUIContainer`，讓舊版編輯器繼續運作並保留其欄位與自訂繪製。

新增行為、執行右鍵選單動作或展開／摺疊行為時，清單會重新整理，同時不會遺失周圍的檢視器狀態。

## 行為右鍵選單

**⋮** 按鈕與行為標題上的右鍵選單提供：

| 動作 | 作用 |
| --- | --- |
| Edit Script | 開啟行為的指令碼資產。 |
| Reset | 將行為重設為預設值。 |
| Save changes in PlayMode | 儲存播放模式期間所做的編輯，並在進入編輯模式時寫回。 |
| Remove | 從狀態機移除行為。 |
| Move Up / Move Down | 重新排列清單中行為的順序。 |
| Copy | 複製行為類型與目前的值。 |
| Paste Behaviour As New | 將複製類型的新行為加入狀態機並貼上值。 |
| Paste Behaviour Values | 將值貼上到相同類型的行為。 |

Unity 目前狀態無法執行的動作（例如非播放模式下的 **Save changes in PlayMode**）會停用。標籤會優先使用 Unity 的翻譯，否則使用套件的在地化。

## 後備機制

當目標不是單一 `AnimatorStateMachine`，或建立檢視時發生例外，會使用 Unity 原生檢視器。在[偏好設定](./Preferences.md)中關閉 **覆寫 Animator 狀態機檢視器** 也會還原原生檢視器。
