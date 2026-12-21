# 工具

一些原本要點好幾層選單才能用的小動作。

## 維護

| 選單                                                                                          | 功能                                                                  |
|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Tools &gt; YKYToolkit &gt; Clear Shader Cache                                                 | 刪除 Unity 已編譯的著色器快取。                                       |
| Tools &gt; YKYToolkit &gt; Force Clear Temp Files                                             | 刪除專案的 `Temp` 資料夾（Unity 會重新建置）。                        |
| Tools &gt; YKYToolkit &gt; Clear Empty Folder                                                 | 移除專案中的空資料夾。                                                |
| Tools &gt; YKYToolkit &gt; Allow Async Compilation                                            | 切換背景著色器編譯；核取記號顯示目前的狀態。                          |
| Assets &gt; YKYToolkit &gt; Asset Backup                                                      | 把選取的資產複製到帶時間戳記的備份資料夾。                            |
| Assets &gt; YKYToolkit &gt; Asset GUID Copy                                                   | 把選取資產的 GUID 複製到剪貼簿。                                      |
| Assets &gt; YKYToolkit &gt; Delete Selected / GameObject &gt; YKYToolkit &gt; Delete Selected | 刪除選取項目並記錄到刪除歷史；受保護的目錄會被拒絕，不會刪除。        |

## 物件

**Set Object and Tag**（GameObject 與 Tools 選單）會在一般物件與僅供編輯器使用的物件之間切換選取項目：啟用中的物件
會被停用並標記為 `EditorOnly`，同時記住先前的標籤與啟用狀態；對停用中的物件再執行一次指令，就會還原兩者。

## 組件

| 選單                                       | 功能                                      |
|--------------------------------------------|-------------------------------------------|
| Copy All Components                        | 複製選取物件的所有組件。                  |
| Paste All Components                       | 把它們貼到另一個物件上。                  |
| Paste All Components With Transform        | 同上，並同時套用複製的 transform。        |
| Copy Transform Tree / Paste Transform Tree | 複製或貼上整個階層及其 transform 與組件。 |

複製的資料會經過剪貼簿，因此可以在場景與預製體之間移動。

## 約束

| 選單                                       | 功能                                   |
|--------------------------------------------|----------------------------------------|
| Convert Unity Constraint To VRC Constraint | 把 Unity 約束換成 VRChat 的對應版本。  |
| Convert VRC Constraint To Unity Constraint | 反向操作，用於在 VRChat 之外製作原型。 |

兩個動作都可以復原，並保留約束設定。

## Unity 資源監視器

**Tools &gt; YKYToolkit &gt; Unity Resource Monitor** 會即時顯示編輯器程序，每 100 毫秒重新整理：CPU 使用率、
已用受控堆積、保留記憶體、已配置記憶體、圖形記憶體、可用保留記憶體與暫存配置器。每個計數都會顯示目前的值，
工具提示則說明它測量什麼。測試時建議保持開啟。

![Unity 資源監視器視窗](/yky-toolkit/resource-monitor.png)

## Discord Rich Presence

Discord SDK 動作（**Initialize / Restart / Shutdown**）控制選用的編輯器 rich presence：編輯器狀態會顯示專案與目前的場景。SDK
僅以編輯器形式提供，永遠不會進入建置；[偏好設定](./Preferences.md)中的 **啟用 Discord Rich Presence** 可以完全關閉連線。

## 事件洩漏偵測器

**Tools &gt; YKYToolkit &gt; Event Leak Detector** 會掃描已開啟場景、選取資產與專案預製體中序列化的 `UnityEvent` 持久呼叫，尋找目標遺失、方法遺失、簽章不符、重複監聽器與無法解析的目標類型。參見[事件洩漏偵測器](./Event-Leak-Detector.md)。

## 效能診斷

**Tools &gt; YKYToolkit &gt; Performance Diagnostics** 會開啟一個用來排查大型專案中編輯器卡頓原因的編輯器視窗。**概觀** 分頁顯示即時指標與主執行緒停頓監視器；**場景複雜度** 與 **專案資產** 則依需求掃描已開啟的場景與專案，並顯示可取消的進度列。參見[效能診斷](./Performance-Diagnostics.md)。

## 指令碼瀏覽器

**Tools &gt; YKYToolkit &gt; Script Browser** 會分別掃描 `Assets/` 與 `Packages/` 下的 `.cs` 指令碼，可在資料夾樹中瀏覽、跨中繼資料與原始碼搜尋，並在指令碼編輯器中開啟指令碼。參見[指令碼瀏覽器](./Script-Browser.md)。

## 虛擬形象批次上傳器

**Tools &gt; YKYToolkit &gt; Avatar Batch Uploader** 會列出放置在場景中且帶有 Avatar Upload Settings 元件的虛擬形象，依專案標籤與搜尋篩選，並批次上傳到 Windows、Android 與 iOS，支援自動擷取縮圖、延後重試、中止按鈕與當機復原，同時顯示進度、結果以及可複製的記錄。參見[虛擬形象批次上傳器](./Avatar-Batch-Uploader.md)。

## 資產工具

- [**資料夾圖示**](./Folder-Icons.md)：指派儲存在資料夾內為 `FolderIcon.asset` 與 `FolderIcon.<ext>` 的自訂 Project 視窗圖示、匯入外部圖片，並從其自訂檢視器編輯圖示。
- [**貼圖容器**](./Texture-Containers.md)：建立 `.ykytexcontainer` 與 `.ykymaskcontainer` 資產，從圖層或打包的遮罩色版產生 `Texture2D`，具備完整的貼圖選項組合與平台覆寫。
- [**Animator 參數曲線**](./Animator-Parameter-Curves.md)：編輯根 Animator 參數曲線、在影格加入或更新關鍵影格，並直接修改關鍵影格的值。

## 設定

- **Tools &gt; YKYToolkit &gt; Preferences** 收納語言、主題色、一般開關（包括[套件匯入](./Package-Import.md)視窗開關）、[套件安全規則](./Package-Security-Rules.md)捷徑、刪除保護與各項歷史的上限。參見[偏好設定](./Preferences.md)。
- **Tools &gt; YKYToolkit &gt; Package Security Rules** 會開啟規則管理員，用於全域遠端規則連結與專案規則。參見[套件安全規則](./Package-Security-Rules.md)。
- **Tools &gt; YKYToolkit &gt; Import Watcher Settings** 會單獨開啟匯入醒目提示設定。參見[匯入監看器](./Import-Watcher.md)。
