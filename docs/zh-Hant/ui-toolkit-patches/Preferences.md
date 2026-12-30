# 偏好設定

在 Windows 開啟 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 開啟 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

![UI Toolkit Patches 偏好設定](/ui-toolkit-patches/preferences.png)

頁面分為 **介面取代**、**Project 瀏覽器**、**Console**、**專案與搜尋工具**、**記憶體與自動清理**與**編輯器效能**。標題列的語言選擇器可在英文、日文、簡體中文與繁體中文之間切換套件介面語言。

## 介面取代

| 設定 | 預設 | 效果 |
| --- | --- | --- |
| 覆寫 Animator 狀態機檢視器 | 開啟 | 顯示 [UI Toolkit Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md)。關閉後使用 Unity 原生檢視器。 |
| 覆寫 Prefab Overrides 視窗 | 開啟 | 顯示 [UI Toolkit Prefab Overrides 視窗](./Prefab-Overrides-Window.md)與 [Prefab 比較](./Prefab-Comparison.md)。關閉後使用 Unity 原生視窗。 |
| 覆寫 Unity 原生對話框 | 關閉 | 以阻塞式 UI Toolkit 對話框取代 `EditorUtility.DisplayDialog` 與 `DisplayDialogComplex`。參見[內容選單與對話框](./Context-Menus.md)。 |
| 使用 UI Toolkit 內容選單 | 關閉 | 以 UI Toolkit 選單取代 Unity `GenericMenu`、選單路徑與自訂內容彈出選單。原生物件內容選單和主選單列下拉選單不受影響。參見[內容選單與對話框](./Context-Menus.md)。 |

每個開關會在對應編輯器繪製時讀取，因此變更後會在下一次開啟或重新整理該編輯器時生效。

## Project 瀏覽器

![Project 瀏覽器偏好設定](/ui-toolkit-patches/preferences-project-browser.png)

以下選項套用於 [Project 瀏覽器](./Project-Browser.md)重寫。

| 設定 | 預設 | 效果 |
| --- | --- | --- |
| 重寫 Project 瀏覽器（試驗） | 關閉 | 以 UI Toolkit 取代 Project 視窗的 IMGUI 內容，同時保留原生視窗宿主、工具列延伸與專案回呼。 |
| 在 Project 瀏覽器顯示檔案後綴 | 開啟 | 在資產名稱後顯示副檔名（`.cs`、`.prefab`、`.asset` 等）。 |
| 交替列背景色 | 開啟 | 在資料夾樹與資產清單／網格中交替顯示列背景。 |
| 資料夾與子資產階級線 | 開啟 | 繪製連接資料夾與子資產的樹狀引導線。 |
| 資料夾內容圖示疊加 | 開啟 | 在資料夾圖示上疊加主要檔案類型的小圖示。 |
| 自訂圖示疊加 | 開啟 | 安裝 lilEditorToolbox 時，繪製其 Icon Overlay 資料中的各資產疊加貼圖。 |
| 資產標記色彩 | 開啟 | 以 Asset Marker 色彩為清單列與網格圖示著色。 |
| Unitypackage 匯入高亮 | 開啟 | 安裝 lilEditorToolbox 時，高亮其選取 Unitypackage 匯入的資產，並在包含它們的資料夾邊緣顯示標記。 |
| Prefab 資訊標籤 | 開啟 | 在 Prefab 名稱後顯示類型標籤（Regular、Variant、Variant: 父物件）。 |
| 材質 Variant 標籤 | 開啟 | 在材質變體上顯示父材質名稱的 Variant 標籤。 |
| 材質渲染佇列標籤 | 開啟 | 顯示每個材質的渲染佇列數值（`Q: ...`）。 |
| 材質 Shader 標籤 | 開啟 | 顯示每個材質的 Shader 名稱，不支援時顯示 `ERROR MATERIAL`。 |

Project 瀏覽器外觀選項預設皆開啟；只有重寫本身預設關閉。

## Console

![Console 偏好設定](/ui-toolkit-patches/preferences-console.png)

頂端開關控制 [Console 視窗](./Console-Window.md)重寫；其餘列設定日誌項目與工具列狀態。

| 設定 | 預設 | 效果 |
| --- | --- | --- |
| 重寫 Console 視窗 | 關閉 | 以 UI Toolkit 檢視取代原生 Console 視窗內容。 |
| 與 Unity Console 設定同步 | 關閉 | 讓下方 Console 選項讀取並寫入 Unity 原生旗標與 `ConsoleWindowLogLineCount`；關閉時使用套件自己的值。 |
| 合併重複日誌 | 開啟 | 將重複日誌合併為含數量氣泡的單一區塊。 |
| 顯示時間戳 | 開啟 | 在每個日誌區塊顯示最後發生時間。 |
| 移除記錄呼叫堆疊 | 將隱藏影格移到最後 | None 不處理堆疊；Strip 移除 `HideInCallstack`／`StackTraceHidden` 影格；Move hidden frames to end 將其保留在最後，讓實際呼叫位置保持最前。 |
| 使用等寬字體 | 關閉 | Console 項目與詳細文字使用等寬字體。 |
| 日誌行數 | 4 | 每個日誌區塊顯示的最大行數（1–10）。 |
| 日誌字體大小 | 11 | Console 日誌項目與詳細文字字體大小（8–24）。 |
| Clear on Play／Clear on Build／Clear on Recompile | Unity 設定 | 一律讀取並寫入 Unity 原生 Console 旗標。 |
| Error Pause | Unity 設定 | 一律讀取並寫入 Unity 原生 Error Pause 設定。 |

開啟同步時，**與 Unity Console 設定同步**下方的列會在偏好設定介面停用，數值跟隨 Unity 原生設定。堆疊削減模式與 **日誌字體大小** 一律由本套件保存。

## 專案與搜尋工具

![專案與搜尋工具偏好設定](/ui-toolkit-patches/preferences-project-tools.png)

四項選項預設皆關閉。

| 設定 | 效果 |
| --- | --- |
| 加速進階物件選擇器 | 從 Unity 進階物件選擇器移除未建立索引的 Asset Database（All）提供者，只保留已索引的 Project 與 Hierarchy 提供者；Unity 內建資源不再列出。 |
| 修復 Asset Previewer 重繪迴圈 | 阻止懸停預覽在每次編輯器更新時強制重繪 IMGUI Project 視窗；預覽仍跟隨滑鼠並在移開時隱藏。 |
| 加速 Unity Search 索引 | 從 Unity 預設 Search 索引排除序列化物件屬性（`p:` 屬性查詢不再符合）。檔案、類型、標籤與資料夾搜尋仍有效；切換後會在背景重建索引。 |
| 修復 Unity Search 資料夾錯誤 | 修正僅篩選查詢在評分檔案名稱為空的資料夾路徑（例如以 `/` 結尾）時拋出 `IndexOutOfRangeException`，避免 `Failed to get fetch Project provider items` 與結果遺失。 |

## 記憶體與自動清理

![記憶體與自動清理偏好設定](/ui-toolkit-patches/preferences-memory.png)

| 設定 | 預設 | 效果 |
| --- | --- | --- |
| 自動卸載未使用資源 | 關閉 | 在編輯器閒置時定期呼叫 `EditorUtility.UnloadUnusedAssetsImmediate(true)`；編譯、匯入、播放或建置時略過。 |
| 清理間隔（秒） | 120 | 自動清理間隔（15–3600）。一次清理釋放少於 16 MB 時，間隔最多延長至 4 倍（上限 3600 秒）；手動清理或釋放足夠記憶體後重設。 |
| 記憶體壓力閾值（MB） | 2048 | 配置記憶體高於此 MB 數且自上次清理以來至少成長 256 MB 時，額外執行清理（每 5 秒檢查，最多每 30 秒一次）。 |
| 清理後裁剪工作集（Windows） | 關閉 | 清理後呼叫 `SetProcessWorkingSetSize(-1, -1)` 將未使用的工作集分頁還給系統；可降低回報記憶體，但之後可能需要從磁碟重新載入。 |
| 立即清理編輯器記憶體 | — | 立即卸載未使用資源並執行記憶體回收。相同動作也可從 **Tools &gt; UI Toolkit Patches &gt; Clean Up Editor Memory** 執行。 |

## 編輯器效能

![編輯器效能偏好設定](/ui-toolkit-patches/preferences-performance.png)

本區選項預設皆關閉。

| 設定 | 預設／範圍 | 效果 |
| --- | --- | --- |
| 限制 Modular Avatar 骨架鎖定 | 關閉 | 以 30 Hz 執行 Modular Avatar 骨架鎖定更新，而非每次編輯器更新；鎖定預覽變換最多延遲 33 毫秒。 |
| 限制 NDMF 屬性監視器 | 關閉 | 以 30 Hz 執行 NDMF `PropertyMonitor.CheckAllObjects`；屬性變更最多延遲 33 毫秒。 |
| 限制編輯器更新頻率 | 關閉 | 編輯時限制 `EditorApplication.update` 頻率，避免被節流的沉重回呼過度驅動其他每影格工作；編譯、匯入、播放或建置時略過。 |
| 編輯器更新頻率上限（Hz） | 120，15–240 | 啟用限制器時每秒最大編輯器更新次數。 |
| 增加 Asset Import Worker 數量 | 關閉 | 將本專案的 Asset Import Worker 期望數量提高到 Unity 預設值以上；關閉後還原先前的值。 |
| Asset Import Worker 數量 | 8，1–CPU 數量 | 本專案平行 Asset Import Worker 的數量。 |
| 最佳化 lilEditorToolbox Hierarchy Polygon Counter | 關閉 | 以每影格快取子樹計數取代每次 Hierarchy 重繪重複呼叫 `GetComponentsInChildren` 與配置 `mesh.triangles`；維持相同多邊形數量與標籤。 |
| 最佳化 Mochie Shader Upgrader | 關閉 | 安裝 Mochie's Unity Shaders 時，先依 shader GUID、變體 parent 與版本標記預篩選材質，並以 Unity 背景 Progress API 與取消功能取代阻塞式掃描／升級進度條。 |

## 儲存的偏好設定

所有套件偏好設定依使用者儲存在 `EditorPrefs`，不會提交到版本控制。金鑰使用前綴 `io.github.ykysnk.ui-toolkit-patches.`。

| 金鑰後綴 | 類型 | 預設 |
| --- | --- | --- |
| `override-state-machine-inspector` | bool | `true` |
| `override-prefab-overrides-window` | bool | `true` |
| `override-native-dialogs` | bool | `false` |
| `use-ui-toolkit-context-menus` | bool | `false` |
| `rewrite-project-browser` | bool | `false` |
| `project-browser-show-suffix` | bool | `true` |
| `project-browser-alternating-background` | bool | `true` |
| `project-browser-hierarchy-lines` | bool | `true` |
| `project-browser-folder-content-overlay` | bool | `true` |
| `project-browser-icon-overlay` | bool | `true` |
| `project-browser-asset-marker` | bool | `true` |
| `project-browser-unitypackage-highlight` | bool | `true` |
| `project-browser-prefab-info` | bool | `true` |
| `project-browser-material-variant` | bool | `true` |
| `project-browser-material-queue` | bool | `true` |
| `project-browser-material-shader` | bool | `true` |
| `rewrite-console` | bool | `false` |
| `console.sync-with-unity` | bool | `false` |
| `console.collapse` | bool | `true` |
| `console.show-timestamp` | bool | `true` |
| `console.callstack-mode` | int | `2`（Move hidden frames to end） |
| `console.monospace` | bool | `false` |
| `console.max-lines` | int | `4` |
| `console.log-font-size` | int | `11` |
| `speed-up-advanced-object-picker` | bool | `false` |
| `fix-asset-previewer-repaint-loop` | bool | `false` |
| `speed-up-unity-search` | bool | `false` |
| `fix-unity-search-folder-score` | bool | `false` |
| `auto-cleanup-unused-assets` | bool | `false` |
| `auto-cleanup-interval-seconds` | int | `120` |
| `auto-cleanup-memory-threshold-mb` | int | `2048` |
| `trim-working-set-after-cleanup` | bool | `false` |
| `limit-editor-update-rate` | bool | `false` |
| `editor-update-rate-limit-hz` | int | `120` |
| `throttle-modular-avatar-armature-lock` | bool | `false` |
| `throttle-ndmf-property-monitor` | bool | `false` |
| `increase-asset-import-workers` | bool | `false` |
| `asset-import-worker-count` | int | `8` |
| `optimize-lil-editor-toolbox-polygon-counter` | bool | `false` |
| `optimize-mochie-shader-upgrader` | bool | `false` |

選擇的介面語言由 `io.github.ykysnk.localization` 依套件在地化 ID 儲存。
