# 概觀

YKY Toolkit 是一組編輯器視窗與右鍵選單動作，用於日常 Unity 工作：安裝套件、監看匯入、監視記憶體、清理快取與編輯 transform。

所有功能都位於 **Tools &gt; YKYToolkit** 底下，右鍵動作則在 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit**
以及組件右鍵選單中。[功能一覽](./Features.md) 把它們全部列在同一處。

## 包含內容

| 視窗                                         | 功能                                                          |
|----------------------------------------------|---------------------------------------------------------------|
| [UPM 安裝器](./UPM-Installer.md)             | 安裝、移除與更新 UPM 套件，並保存可重複使用的套件清單。       |
| [套件匯入](./Package-Import.md)             | 以預覽與靜態安全性檢查取代 Unity 的 Import Unity Package 對話框。 |
| [套件安全規則](./Package-Security-Rules.md) | 匯入安全性掃描背後的 JSON 規則，並包含專案規則與全域遠端連結。 |
| [匯入監看器](./Import-Watcher.md)            | 記錄匯入了什麼、何時與從何處匯入，並依副檔名醒目提示新資產。  |
| [資料夾圖示](./Folder-Icons.md)              | 指派儲存在資料夾內為 `FolderIcon.asset` 與貼圖的個別資料夾圖示。 |
| [貼圖容器](./Texture-Containers.md)          | 從合成的圖層或打包的遮罩色版產生 `Texture2D` 資產。            |
| [Animator 參數曲線](./Animator-Parameter-Curves.md) | 直接編輯根 Animator 參數曲線、關鍵影格與值。           |
| [事件洩漏偵測器](./Event-Leak-Detector.md) | 找出遺失、失效、不符與重複的 UnityEvent 持久監聽器。           |
| [效能診斷](./Performance-Diagnostics.md)     | 編輯器即時指標、主執行緒停頓監視，以及場景與專案資產掃描。         |
| [指令碼瀏覽器](./Script-Browser.md)          | 可瀏覽、可搜尋的 Assets 與 Packages C# 指令碼檢視。              |
| [虛擬形象批次上傳器](./Avatar-Batch-Uploader.md) | 儲存虛擬形象上傳中繼資料，為放置在場景中的虛擬形象建立索引，並批次上傳到 Windows、Android 與 iOS。 |
| 刪除歷史                                     | 列出本次工作階段中被刪除與重新建立的資產。                    |
| Unity 資源監視器                             | 編輯器程序的即時記憶體與 CPU 計數。                           |
| [工具](./Tools.md)                           | 快取清理、資產備份、GUID 複製、約束轉換與組件複製／貼上。     |
| [Transform 檢視器](./Transform-Inspector.md) | 具備表達式、對齊、剪貼簿與鎖定的強化版 transform 檢視器。     |
| Transform Expression Help                    | 表達式語法的速查表，可搜尋並複製範例。                        |
| [偏好設定](./Preferences.md)                 | 語言、主題色、刪除保護、套件匯入開關、規則入口與各項歷史的上限。 |

視窗文字都有翻譯；語言選擇器是[偏好設定](./Preferences.md)頁面的第一張卡片。

## 相依套件

| 套件                            | 原因                                        |
|---------------------------------|---------------------------------------------|
| `io.github.ykysnk.utils`        | 檢視器基底類別、GUI 輔助工具與 UPM 用戶端。 |
| `io.github.ykysnk.localization` | 編輯器字串；這些視窗都有翻譯。              |

兩者都是 VPM 相依套件並會自動解析。VRChat Avatars SDK（`com.vrchat.avatars`）是選用的，只有[虛擬形象批次上傳器](./Avatar-Batch-Uploader.md)需要它，不會自動安裝。`jp.lilxyzw.editortoolbox` 是選用的，且 `.unitypackage` 匯入不需要它：工具組會以自己的[套件匯入視窗](./Package-Import.md)取代 Unity 的 Import Unity Package 對話框，可在[偏好設定](./Preferences.md)中關閉以恢復 Unity 的對話框。CC0 VRChat 元件圖示（由 lilxyzw 提供）
已隨工具組內建，因此圖示取代與[元件圖示](./Preferences.md)對應無需它即可使用。
