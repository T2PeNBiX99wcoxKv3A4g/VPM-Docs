# 安裝

套件為 `io.github.ykysnk.ui-toolkit-patches`，透過位於 <https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/> 的儲存庫發佈。

將儲存庫加入 ALCOM 或 VPM CLI，然後安裝 **UI Toolkit Patches**。其 VPM 相依套件 `io.github.ykysnk.utils` 與 `io.github.ykysnk.localization` 會自動安裝。需要 Unity 2022.3 或更新版本。

## 安裝之後

套件會自動啟用，不會新增需要開啟的選單項目。在使用已修補的 Unity 編輯器時，其 UI Toolkit 檢視會隨之出現：

- 選取 `AnimatorStateMachine` 以查看 [Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md)。
- 開啟 Prefab 實例的覆寫以查看 [Prefab 覆寫視窗](./Prefab-Overrides-Window.md)與 [Prefab 比較](./Prefab-Comparison.md)。
- 在[偏好設定](./Preferences.md)開啟 **重寫 Project 瀏覽器（試驗）** 以使用 [Project 瀏覽器](./Project-Browser.md)。
- 在偏好設定開啟 **重寫 Console 視窗** 以使用 [Console 視窗](./Console-Window.md)。
- 開啟 **Use UI Toolkit Context Menus** 或 **Override Native Unity Dialogs** 以使用[內容選單與對話框](./Context-Menus.md)。
- 在 Windows 開啟 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 開啟 **Unity &gt; Preferences &gt; UI Toolkit Patches** 以變更所有[偏好設定](./Preferences.md)。

Animator 與 Prefab 覆寫預設啟用；Project 瀏覽器、Console、內容選單與對話框取代預設關閉。

## 更新

照常從 VPM 用戶端更新套件。已安裝的檢視會跟隨 VPM 選取的版本；套件不會建立專案資產。
