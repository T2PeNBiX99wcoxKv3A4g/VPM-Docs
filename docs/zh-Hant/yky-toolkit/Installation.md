# 安裝

用 ALCOM、VPM CLI，或把儲存庫加入專案來安裝 `io.github.ykysnk.yky-toolkit`。套件相依於 `io.github.ykysnk.utils` 與
`io.github.ykysnk.localization`，VPM 會一併安裝。

## 安裝之後

視窗會出現在 **Tools &gt; YKYToolkit** 底下：

- UPM Installer
- Import Watcher and Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Folder Icon
- Preferences
- Clear Shader Cache, Force Clear Temp Files, Clear Empty Folder, Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

右鍵動作會加入 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit** 與組件選單，而 **Assets &gt; Create &gt; YKYToolkit** 會加入 Texture Container 與 Mask Texture Container 資產。參見[資料夾圖示](./Folder-Icons.md)、[貼圖容器](./Texture-Containers.md) 與 [Animator 參數曲線](./Animator-Parameter-Curves.md)。

## 選用：lilEditorToolbox

安裝 `jp.lilxyzw.editortoolbox` 之後，工具組會透過它匯入 `.unitypackage` 檔案，偏好設定的一般開關可用其隨附的 CC0 VRChat 圖示取代 Inspector 元件圖示。沒有它時，工具組會退回 Unity 自己的匯入器，該開關會隱藏，但元件圖示對應清單仍可使用。
