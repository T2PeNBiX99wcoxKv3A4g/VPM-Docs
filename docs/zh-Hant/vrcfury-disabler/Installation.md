# 安裝

VRCFury Disabler 是 VPM 套件 `io.github.ykysnk.vrcfury-disabler`。它透過 VPM 儲存庫清單 <https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/> 發布，原始碼與版本位於 [GitHub](https://github.com/T2PeNBiX99wcoxKv3A4g/VPM.VRCFuryDisabler)。

## 使用 VPM 用戶端安裝

1. 在 ALCOM 的 VPM 儲存庫設定（**Add Repository**）或 VPM CLI 中加入儲存庫清單 `https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/index.json`。
2. 從套件清單將 **VRCFury Disabler**（`io.github.ykysnk.vrcfury-disabler`）安裝到 Unity 專案。
3. 讓 VPM 解析相依套件；相依套件會隨本套件一起安裝。

## 環境需求

- **Unity 2022.3** 或更新版本（`package.json` 中的 `"unity": "2022.3"`）。
- **VRCFury**（`com.vrcfury.vrcfury`）**1.1384.0 或更新版本**。所有修補目標都透過完整型別名稱與方法名稱反射解析，編譯時從不參照 VRCFury 組件。若 VRCFury 更新改變了目標，遺失的目標會由工具套件修補框架記錄為警告，該開關不會生效。
- **僅限編輯器**：組件只針對編輯器編譯（`includePlatforms: ["Editor"]`），不會對 Avatar 或世界加入執行階段元件或資源。
- **VRChat SDK 套件為選用**。編輯器組件宣告了 `com.vrchat.base`（`VRCF_DISABLER_BASE`）、`com.vrchat.avatars`（`VRCF_DISABLER_AVATARS`）與 `com.vrchat.worlds`（`VRCF_DISABLER_WORLDS`）的版本定義：Avatar 與世界進度視窗修補只在對應 SDK 套件存在時才編譯。其餘開關不需要這些 SDK 套件即可運作。

## 相依套件

三個相依都在 `package.json` 中宣告為 VPM 相依，會隨本套件自動安裝：

| 套件 | 最低版本 | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | 修補載入器使用的 `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、反射輔助、`ExportsPatchLoader` 與日誌。 |
| `io.github.ykysnk.localization` | `1.1.0` | 在地化的視窗與 Preferences 文字、標題列語言選擇器，以及透過 `UpdateHelper` 的即時文字繫結。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | 被修補的套件；其類別與方法在執行階段依完整名稱查找。 |

修補載入器透過 `[assembly: ExportsPatchLoader(typeof(Loader))]` 匯出，其 Harmony ID 為 `io.github.ykysnk.vrcfury-disabler.patches`。

## 設定儲存位置

每個開關都是依使用者儲存在 Unity `EditorPrefs` 中的布林值，鍵為前綴 `io.github.ykysnk.vrcfury-disabler.` 加上開關 ID，例如 `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite`。所有鍵的預設值都是 `false`（關閉）。

- `EditorPrefs` 在同一使用者與編輯器環境開啟的所有 Unity 專案之間共用。它不會儲存在專案中，也不會提交到版本控制。
- 獨立視窗與 Preferences 頁面讀寫同一組鍵，因此始終顯示相同的值。在任一檢視變更開關，另一個檢視會即時更新。
- 選定的 UI 語言由 `io.github.ykysnk.localization` 依套件 ID `io.github.ykysnk.vrcfury-disabler` 儲存。
- 解除安裝本套件不會刪除 `EditorPrefs` 鍵。若希望保持乾淨狀態，請在解除安裝前關閉所有開關（或使用各卡片的 **全不選** 按鈕）。

## 安裝之後

- 開啟 **Tools &gt; VRCFury Disabler** 或 **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS 上為 **Unity &gt; Preferences &gt; VRCFury Disabler**）。
- 所有開關初始皆為關閉，因此在啟用開關之前，安裝本套件不會改變任何行為。
- 頂部免責聲明、卡片、**全選** / **全不選** 按鈕與重新載入橫幅見[介面](./Interface.md)與[重新載入](./Reloading.md)。

## 更新

照常透過 VPM 用戶端更新套件。由於修補目標在執行階段依完整型別名稱與方法名稱解析，VRCFury 更新重新命名或刪除目標不會破壞編譯；受影響的修補會記錄找不到目標的警告，並在 VRCFury Disabler 更新前保持無效。若啟用了任何開關並想回報問題，請先關閉所有功能；參見[概述](./Overview.md)中的免責聲明。
