# 安裝

用 ALCOM、VPM CLI，或把儲存庫加入專案來安裝 `io.github.ykysnk.yky-toolkit`。套件相依於 `io.github.ykysnk.utils` 與
`io.github.ykysnk.localization`，VPM 會一併安裝。

## 安裝之後

視窗會出現在 **Tools &gt; YKYToolkit** 底下：

- UPM Installer
- Package Security Rules
- Import Watcher and Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Performance Diagnostics
- Script Browser
- Avatar Batch Uploader（需要 VRChat Avatars SDK）
- Folder Icon
- Preferences
- Clear Shader Cache, Force Clear Temp Files, Clear Empty Folder, Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

匯入 `.unitypackage` 時，也會開啟工具組的[套件匯入視窗](./Package-Import.md)，而非 Unity 的 Import Unity Package 對話框；它包含預覽與由[套件安全規則](./Package-Security-Rules.md)驅動的靜態安全性檢查。可在[偏好設定](./Preferences.md)中關閉 **使用 YKY Toolkit 套件匯入視窗** 以恢復 Unity 的對話框。

右鍵動作會加入 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit** 與組件選單，而 **Assets &gt; Create &gt; YKYToolkit** 會加入 Texture Container 與 Mask Texture Container 資產。參見[資料夾圖示](./Folder-Icons.md)、[貼圖容器](./Texture-Containers.md) 與 [Animator 參數曲線](./Animator-Parameter-Curves.md)。

[虛擬形象批次上傳器](./Avatar-Batch-Uploader.md) 僅在安裝了 VRChat Avatars SDK（`com.vrchat.avatars`）時可用；工具組本身不依賴它，沒有它也能正常使用。

## 選用：lilEditorToolbox

`jp.lilxyzw.editortoolbox` 是選用的。工具組的[套件匯入視窗](./Package-Import.md)、VRChat 元件圖示與[元件圖示](./Preferences.md)對應無需它即可使用；套件匯入取代功能可在[偏好設定](./Preferences.md)中切換。
