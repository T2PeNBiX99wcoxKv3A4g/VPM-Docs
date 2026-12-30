# Console 視窗

Console 重寫以 UI Toolkit 檢視取代 Unity 原生 Console 視窗內容，同時保留原生 Console 視窗、分頁與日誌儲存。它新增搜尋、合併重複日誌、可點擊檔案路徑、每筆行數限制、可調整大小的詳細面板與日誌字體大小。

在[偏好設定](./Preferences.md)中啟用 **重寫 Console 視窗**。此選項預設關閉；關閉後會還原原生 Console 視窗。

![Console 視窗：工具列、日誌項目與詳細面板](/ui-toolkit-patches/console-window.png)

## 工具列

- **Clear** 及其下拉選單：**Clear on Play**、**Clear on Build**、**Clear on Recompile**。
- **Collapse** 合併重複日誌，以及 **Error Pause** 在錯誤時暫停播放模式。
- Editor／連線玩家下拉選單與 **Settings** 選單。
- 具欄位內清除按鈕的**搜尋**欄位。
- 可點擊的**一般**、**警告**與**錯誤**計數器，可切換對應日誌篩選。

## 日誌清單

每個日誌區塊顯示嚴重程度圖示，以及設定的單行訊息與堆疊行數（預設 4 行，偏好設定可調 1–10 行）。啟用 **Collapse** 時，重複項目會顯示數量氣泡。日誌順序依最後發生時間排列：相同日誌再次出現時，其區塊會移到最下方並更新時間。

清單位於底部時會跟隨新日誌；向上捲動後則保留捲動位置。單擊區塊會選取，若有物件內容亦會選取並標示該物件；雙擊會開啟其來源檔案。選取區塊會保持高亮。

## 詳細面板

可調整大小的底部詳細面板顯示完整選取日誌，支援自動換行、文字選取／複製，以及可開啟記錄檔案與行號的檔案路徑超連結。其工具列包含 **Copy Log** 與 **Open Source**，複製後會短暫顯示回饋。超連結只出現在詳細面板，不會出現在清單列。

右鍵點擊日誌區塊可 **Copy Log**、**Copy Message**（不含時間戳與堆疊）、**Open Source** 與 **Select Context Object**。右鍵點擊空白清單區域可 **Copy Visible Logs** 或清除 Console。

## 鍵盤與堆疊模式

| 按鍵 | 動作 |
| --- | --- |
| `Ctrl+F` | 聚焦搜尋欄位 |
| `Escape` | 清除搜尋（或關閉目前彈出選單） |
| `Up`／`Down` | 已選取區塊時切換選取的日誌 |
| `Enter` | 開啟選取日誌的來源檔案 |
| `Ctrl+C` | 複製選取日誌 |

**Strip logging callstack** 有三種模式：

- **None**：不處理堆疊。
- **Strip logging callstack**：移除標記 `HideInCallstack` 或 `StackTraceHidden` 的方法影格，將 Unity 式削減延伸到兩種屬性。
- **Move hidden frames to end**（預設）：保留這些影格但移到可見呼叫堆疊之後，讓實際呼叫位置保持最前。

## 選項與偏好設定

[偏好設定](./Preferences.md)的 Console 區塊提供與視窗內 Settings 選單相同的選項：**Sync with Unity Console Settings**、**Collapse**、**Show Timestamp**、堆疊模式、**Use Monospace font**、**Log Entry Lines**（1–10）、**Log Font Size**（8–24，預設 11）、**Clear on Play／Build／Recompile**、**Error Pause** 與原生 Stack Trace Logging 子選單。

**Clear on Play**、**Clear on Build**、**Clear on Recompile** 與 **Error Pause** 一律讀取並修改 Unity 原生 Console 設定。開啟 **Sync with Unity Console Settings** 時，其餘 Console 選項也會跟隨並修改 Unity 原生旗標與 `ConsoleWindowLogLineCount`；關閉時由套件保存各自的值。堆疊削減模式與日誌字體大小不受 Unity 設定影響。

在[偏好設定](./Preferences.md)關閉 **重寫 Console 視窗** 會還原原生 Console 視窗。
