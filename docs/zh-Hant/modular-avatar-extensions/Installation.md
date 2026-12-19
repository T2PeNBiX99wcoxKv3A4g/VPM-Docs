# 安裝

套件為 `io.github.ykysnk.modular-avatar-extensions`，透過位於 <https://t2penbix99wcoxkv3a4g.github.io/VPM/> 的儲存庫發佈。

將儲存庫加入 ALCOM 或 VPM CLI，然後安裝 **Modular Avatar Extensions**。其 VPM 相依套件——Modular Avatar、`io.github.ykysnk.utils` 與 `io.github.ykysnk.localization`——會自動安裝。需要 Unity 2022.3 或更新版本。

虛擬形象功能使用 VRChat SDK；也請在專案中安裝 `com.vrchat.base` 與 `com.vrchat.avatars`（VRChat Creator Companion 或 ALCOM 會為 VRChat 虛擬形象專案加入它們）。

## 安裝之後

元件會出現在 **Add Component &gt; Modular Avatar EX** 底下。選單中的分類包括 **Constraint** 與 **Reference Extra Datas**；其餘元件直接位於 **Modular Avatar EX** 底下。完整清單請參見[概觀](./Overview.md)，個別元件請參見[圖示產生器](./Icons.md)或 [Transform 與階層](./Transform-and-Hierarchy.md)。

- 將元件加到虛擬形象物件上，並在檢視器中設定。大多數元件在效果套用後會從建置後的虛擬形象中移除；請參閱各頁面了解它是編輯器輔助工具、建置時期包裝器還是建置時期變更。
- **Layer Index Control** 是狀態機行為。請從 Animator 的行為選單將它加到 Animator 圖層的狀態機。
- 建置變更由 Modular Avatar 的 NDMF 建置管線套用。照常透過 Modular Avatar／NDMF 建置虛擬形象，即可看到轉換後的結果。

## 更新

照常從 VPM 用戶端更新套件。元件及其檢視器版面會依 VPM 選擇的版本而定；套件不會建立任何專案資產。
