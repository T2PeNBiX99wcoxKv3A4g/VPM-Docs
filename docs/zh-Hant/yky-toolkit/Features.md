# 功能一覽

工具組新增的所有內容，依出現的位置分組。詳細說明請見各連結頁面。

## 視窗

- [**UPM 安裝器**](./UPM-Installer.md) — 安裝、移除與更新 UPM 套件；以專案為單位的已儲存套件清單；可把清單
  複製成 JSON 的產生器；只加入有新版本套件的更新檢查。
- [**套件匯入**](./Package-Import.md) — 以 UI Toolkit 視窗取代 Unity 的 Import Unity Package 對話框，顯示套件
  樹狀結構、貼圖、材質、模型、預製體與文字的預覽，以及匯入前的靜態安全性掃描。
- [**套件安全規則**](./Package-Security-Rules.md) — 套件安全性掃描背後的 JSON 驅動靜態規則，內含 52 條內建
  規則、專案規則、舊版規則載入器與全域遠端規則連結。
- [**匯入監看器**](./Import-Watcher.md) — 每次編輯器工作階段一份記錄，記錄 Unity 匯入了哪些資產，依日期與時間分組；搜尋、
  重新整理與清除；已不存在的資產會以紅色標示。
- [**Import Watcher Settings**](./Import-Watcher.md) — 醒目提示顏色與持續時間、各副檔名的顏色，以及歷史的大小。
- [**刪除歷史**](./Import-Watcher.md) — 本次工作階段中被刪除或重新建立的路徑，包含路徑、GUID、副檔名與時間；
  可複製任一值；可設定的記錄上限。
- [**Unity 資源監視器**](./Tools.md) — 七個即時計數，每 100 毫秒重新整理。
- [**Transform Expression Help**](./Transform-Inspector.md) — 可搜尋的表達式速查表，範例可點擊複製。
- [**資料夾圖示**](./Folder-Icons.md) — 指派儲存在資料夾內為 `FolderIcon.asset` 與 `FolderIcon.<ext>` 的個別資料夾
  Project 視窗圖示，並可匯入外部圖片與使用自訂資產檢視器。
- [**貼圖容器**](./Texture-Containers.md) — `.ykytexcontainer` 與 `.ykymaskcontainer` 資產，可從圖層或打包的遮罩
  色版產生 `Texture2D`，並具備進階貼圖選項與各平台覆寫。
- [**Animator 參數曲線**](./Animator-Parameter-Curves.md) — 編輯根 Animator 參數曲線、在影格加入關鍵影格，並直接
  變更關鍵影格的值即時重新整理。
- [**事件洩漏偵測器**](./Event-Leak-Detector.md) — 檢查已開啟場景、選取資產與預製體中序列化的 UnityEvent 持久
  監聽器，找出目標遺失、方法遺失、簽章不符、重複與無法解析的目標類型。
- [**效能診斷**](./Performance-Diagnostics.md) — 編輯器卡頓診斷：即時指標、主執行緒停頓監視器，以及依需求執行的
  場景複雜度與專案資產掃描。
- [**指令碼瀏覽器**](./Script-Browser.md) — 分別掃描 `Assets/` 與 `Packages/` 下的 `.cs` 指令碼，提供資料夾樹、
  中繼資料與原始碼搜尋以及詳細資料窗格。
- [**虛擬形象批次上傳器**](./Avatar-Batch-Uploader.md) — 在僅限編輯器的 Avatar Upload Settings 元件中儲存
  每個虛擬形象的上傳中繼資料，以專案標籤為放置在場景中的虛擬形象建立索引，並支援自動擷取縮圖、延後重試、中止按鈕與當機復原，附進度與結果地批次上傳到 Windows、Android 與 iOS。
- [**偏好設定**](./Preferences.md) — 語言、主題色、一般開關、套件安全規則入口、刪除保護，以及兩份歷史的上限。

## Tools 選單

- **Clear Shader Cache** — 刪除 Unity 已編譯的著色器快取。
- **Force Clear Temp Files** — 刪除專案的 `Temp` 資料夾；Unity 會重新建置。
- **Clear Empty Folder** — 在確認並顯示數量之後移除空資料夾。
- **Allow Async Compilation** — 背景著色器編譯；核取記號顯示目前的狀態。
- **Set Object and Tag** — 在一般物件與僅供編輯器使用的物件之間切換選取項目。
- **Discord SDK Initialize / Restart / Shutdown** — 控制選用的編輯器 rich presence。

## Assets 選單

- **Asset Backup** — 把選取的資產複製到帶時間戳記的備份資料夾。
- **Asset GUID Copy** — 複製選取資產的 GUID。
- **Delete Selected** — 透過確認對話框刪除，並把路徑記錄到刪除歷史。

## Create 選單

- **Texture Container** 與 **Mask Texture Container** 會在 `Assets > Create > YKYToolkit` 下建立 `.ykytexcontainer` / `.ykymaskcontainer` 資產。

## Animator 參數曲線

`Animator Parameter Curves` 可從 `Tools > YKYToolkit`、`Assets > YKYToolkit` 與 Animation 視窗分頁右鍵選單
（`YKY Toolkit > Animator Parameter Curves...`）使用。

## GameObject 與組件選單

- **Set Object and Tag** — 停用物件並標記為 `EditorOnly`，同時記住先前的標籤與啟用狀態；再執行一次即可還原
  兩者。
- **Copy All Components** / **Paste All Components** — 把一個物件的所有組件搬到另一個物件。
- **Paste All Components With Transform** — 同上，並同時包含 transform。
- **Copy Transform Tree** / **Paste Transform Tree** — 整個階層連同其 transform 與組件。
- **Convert Unity Constraint To VRC Constraint** / **Convert VRC Constraint To Unity Constraint** — 在保留設定
  的情況下互換這兩種約束類型。
- **Delete Selected** — 與 Assets 選單中相同的刪除動作。

## Transform 檢視器

預設的 Transform 檢視器會被強化版取代：

- **局部空間** 與 **世界空間** 卡片，各自包含位置、旋轉與縮放。
- 每個欄位都支援算術：`2 + 3`、`10 / 4`、`1.5 * 2`；結果會套用到每個選取的物件。
- 輸入時顯示表達式建議，可用 `↑`／`↓`、Enter 與 Tab。
- 整張卡片與單一屬性都有複製、貼上、隨機與重設。
- 縮放上的連結按鈕可切換比例約束。
- 對齊：參考模式（軸心、底部、中心）、**對齊至父物件**、以射線投射的 **對齊至地面**，以及 **清除父物件**。
- **鎖定變換**，會停用該物件的整個檢視器。
- **階層路徑**，附有複製按鈕。
- 位置、旋轉與縮放的 **小數位數**（`-1` 會關閉四捨五入）。
- **預設 UI**，會展開 Unity 自己的檢視器以處理預製體覆寫。
- 多物件編輯會顯示共用的值，差異則顯示 `—`，且每項變更都會經過 `Undo`。

## Project 視窗

- 匯入的資產會以醒目提示顏色上色片刻後淡出。
- 每個副檔名可以有自己的顏色，在圖示檢視中顯示為外框，在清單檢視中顯示為底線。
- 收到檔案的資料夾也會一併醒目提示。
- 資料夾可以有儲存在資料夾內為 `FolderIcon.asset` 與 `FolderIcon.<ext>` 的自訂圖示；參見[資料夾圖示](./Folder-Icons.md)。

## 編輯器行為

- **套件匯入視窗**：開啟 `.unitypackage` 時會使用[套件匯入視窗](./Package-Import.md)，提供預覽與靜態[套件安全規則](./Package-Security-Rules.md)掃描；High/Critical 的發現會封鎖匯入，除非明確覆寫。可在[偏好設定](./Preferences.md)中切換，以恢復 Unity 的對話框。
- **刪除保護**：`Assets` 與 `Packages` 一律拒絕刪除，額外的目錄可在[偏好設定](./Preferences.md)中新增。
- **刪除確認**：對話框會列出將被移除的內容，也可以關閉。
- 可從選單或偏好設定切換**背景著色器編譯**。
- **Discord rich presence** 會顯示專案與目前的場景，也可以完全關閉。
- **已翻譯的視窗**：英文、日文、簡體中文與繁體中文，可在偏好設定中切換。
- **主題色**：所有視窗與 Transform 檢視器中的區段標題、醒目提示與按鈕共用同一個顏色。
