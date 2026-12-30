# Project 瀏覽器

Project 瀏覽器會以 UI Toolkit 檢視取代 Project 視窗的 IMGUI 內容，同時保留原生 Project 視窗作為宿主。工具列延伸、焦點處理與 `projectWindowItemOnGUI` 回呼仍可運作。

在[偏好設定](./Preferences.md)中啟用 **重寫 Project 瀏覽器（試驗）**。此選項預設關閉；關閉後會還原原生 Project 視窗。

![Project 瀏覽器：資料夾樹、資產清單、標記與標籤](/ui-toolkit-patches/project-browser.png)

## 版面與工具列

- 左側**資料夾樹**包含 Favorites、Tags、Assets 與 Packages 區塊。
- **路徑列**可點擊資料夾段落，並以箭頭選單列出子資料夾。
- 右側為**資產清單或網格**，底部列顯示選取路徑與圖示大小滑桿。
- **Create**（`+`）按鈕與下拉選單、**Back**／**Forward** 歷史按鈕（`Ctrl+[`／`Ctrl+]`）、**Favorite** 切換、**Asset Marker** 調色盤與 **Tags** 按鈕。
- **搜尋**欄位、清除按鈕與進階 Search 視窗按鈕。搜尋範圍包含 **All**、**In Packages**、**In Assets** 與 **Selected Folder**；可組合類型、標籤與匯入記錄篩選，並可儲存搜尋。
- **隱藏套件**顯示切換與隱藏套件數量。狀態與資料夾樹寬度依專案儲存。

## 資料夾樹與搜尋

Favorites 讀取 Unity 原生儲存搜尋樹（All Materials、All Models、All Prefabs、自訂儲存搜尋），以及從原生 `Assets/Add to Favorites` 選單加入的專案書籤。套件以顯示名稱列出。展開的資料夾與 Favorites 會依專案記住。

資料夾與子資產的階級線由 UI Toolkit 繪製。沒有展開箭頭的列會讓連接線延伸到圖示；有箭頭的列則保留箭頭空間。資料夾圖示可疊加顯示資料夾內主要檔案類型的小圖示。

搜尋使用 `AssetDatabase.FindAssets`；搜尋時點擊資料夾會離開搜尋並開啟該資料夾。結果列會保留完整資產位置。

## 資產清單與網格

- **清單／樹狀模式**（滑桿最左，16 px）：UI Toolkit `TreeView`，具備可摺疊子資產的原生展開箭頭與自然檔名排序。
- **圖示網格**（將滑桿向右拖曳，最大 64 px）：模型、材質等資產以非同步 `AssetPreview` 縮圖顯示。
- 瀏覽與搜尋結果各自記住圖示大小（預設瀏覽清單 16 px、搜尋網格 32 px）。
- **Ctrl + 滑鼠滾輪**以 4 px 為單位調整目前圖示大小，並更新滑桿與儲存值。
- 底部列顯示選取路徑、項目圖示與大小滑桿。

## 標記、標籤與外觀

- **Asset Markers** 使用依專案儲存的色彩為清單列與網格圖示著色。工具列標記調色盤提供預設色票與可開啟 Unity Color Picker 的自訂色彩方塊；**Apply** 套用到選取的資產／資料夾，**Remove Marker** 清除標記。
- **Project Tags** 可建立具名稱與色彩（色彩選擇器／十六進位值）的標籤、指派或移除選取資產／資料夾的標籤，並刪除標籤。標籤會以彩色徽章顯示在資產列上，也會列於資料夾樹的 **Tags** 區塊；選取標籤會將右側篩選為其資產。
- **Prefab Info Badges** 顯示一般／變體類型與父物件；材質列會顯示 **Material Variant**、**Render Queue**（`Q: ...`）與 **Shader** 徽章。
- **Folder Content Overlay**、**Custom Icon Overlays**（安裝 lilEditorToolbox 時讀取其 Icon Overlay 資料）、**Alternating Row Backgrounds**、**Folder & Subasset Hierarchy Lines**、**Unitypackage Import Highlight** 與 **Show File Suffix** 皆可在[偏好設定](./Preferences.md)切換。
- 安裝 [lilEditorToolbox](https://github.com/lilxyzw/lilEditorToolbox) 時，其 Unitypackage 選擇器會以相同圖示、匯入記錄與彈出選單行為的 UI Toolkit 工具列按鈕呈現；未安裝 lilEditorToolbox 時不會顯示此按鈕。
- 安裝 lilEditorToolbox 時，重寫啟用期間會隱藏其自身的 Project Extension IMGUI 繪製與 asset-marker／unitypackage 工具列按鈕，避免重複繪製；自訂專案擴充回呼仍會運作。

## 操作與快捷鍵

| 操作 | 方式 |
| --- | --- |
| 開啟選取項目 | 雙擊或 `Enter` |
| 就地重新命名 | `F2` 或 `Assets > Rename` 內容選單 |
| 刪除 | `Delete`（安裝 YKYToolkit 時會先路由到其刪除對話框） |
| 複製／剪下／貼上 | `Ctrl+D`／`Ctrl+X`／`Ctrl+C`／`Ctrl+V` |
| 全選目前可見項目 | `Ctrl+A` |
| 取消選取 | `Shift+D` 或點擊空白區域 |
| 上一頁／下一頁 | `Ctrl+[`／`Ctrl+]` |
| 前往上一層資料夾 | `Backspace` |
| 移動選取項目 | 方向鍵（網格依畫面位置移動） |
| 從搜尋結果移動選取項目 | 搜尋欄位中按 `Up`／`Down` |
| 聚焦／清除搜尋 | `Ctrl+F`／`Escape` |
| 重新整理資產 | `Ctrl+R` |
| 調整圖示大小 | `Ctrl` + 滑鼠滾輪或底部滑桿 |
| 內容選單 | 右鍵點擊列、資料夾樹列或空白區域 |

資產與資料夾可拖曳到資料夾樹列、清單列或路徑列段落，並以 `AssetDatabase.MoveAsset` 移動。拖曳也會啟動原生 `DragAndDrop` 操作，供 Editor Patcher 的 Object Shelf 等工具使用。從作業系統拖入的檔案會複製到目標 `Assets` 資料夾；名稱衝突時自動加入數字後綴，`.unitypackage` 檔案則開啟套件匯入器。

原生 `Assets` 內容選單會等到重新繪製後才開啟，讓被點擊的列在選單下方先高亮。擴充回呼（`EditorApplication.projectWindowItemOnGUI` 與 `projectWindowItemInstanceOnGUI`）仍會透過具對應縮排矩形的 `IMGUIContainer` 疊加層呼叫，包括子資產。

## 後備機制

在[偏好設定](./Preferences.md)關閉 **重寫 Project 瀏覽器（試驗）** 會還原原生 Project 視窗。其他 Project 瀏覽器外觀選項仍會保存，待重新啟用時套用。
