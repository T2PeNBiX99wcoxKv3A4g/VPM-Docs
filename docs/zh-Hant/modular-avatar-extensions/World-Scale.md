# MAEX World Scale

**Add Component &gt; Modular Avatar EX &gt; MAEX World Scale** 會讓物件維持單位世界縮放，補償被縮放的父物件。在編輯器中，它會更新局部縮放以跟隨世界縮放 (1, 1, 1)；在建置期間，它會加入一個縮放約束，其來源是套件內附的世界參照預製體。

![MAEX World Scale 檢視器](/modular-avatar-extensions/world-scale.png)

檢視器有一個 **Settings** 區段，其中一個開關：

- **Editor Only**：開啟時，建置流程會略過元件，只套用編輯器預覽。關閉時（預設），建置會加入執行階段約束。

下方資訊方塊顯示 *「此物件的縮放跟隨世界縮放。」*

在編輯器中，`Update` 會在編輯模式下的場景物件上執行（播放模式下不執行），無論 **Editor Only** 為何。它會計算使物件世界失真縮放等於 (1, 1, 1) 的局部縮放，四捨五入到小數兩位，並在變更時寫入。該局部縮放是父物件失真縮放的倒數，若物件沒有父物件則為 (1, 1, 1)。由於不會補償非均勻縮放父物件的旋轉與剪切，只有在父物件均勻縮放時結果才精確。

建置步驟是 **Generating** 階段中的 `WorldScalePass`。它會收集虛擬形象中所有 **Editor Only** 關閉的 World Scale 元件。它會依 GUID 載入內附的 `World.prefab`（位於原點、transform 為單位矩陣且名為 `World` 的物件），若缺少該資產則回報 **World Prefab Not Found**。對每個剩餘元件，它會在物件上加入縮放約束：

| 建置環境 | 加入的元件 | 來源與設定 |
| --- | --- | --- |
| 存在 VRChat SDK 基礎（`MAEX_VRCSDK3_BASE`） | `VRCScaleConstraint` | 來源為 `World` 預製體的 transform，權重 1；Locked 與 IsActive 開啟。 |
| 沒有 VRChat SDK 基礎 | Unity `ScaleConstraint` | 來源 transform 為 `World` 預製體的 transform，權重 1；locked 與 constraint 啟用。 |

在兩種情況下，物件的世界縮放都會跟隨參照世界預製體的單位縮放。啟用 **Editor Only** 時，不會加入約束，元件會在 PlatformFinish 移除，只留下編輯器預覽寫入的局部縮放。元件本身會從建置後的虛擬形象中移除。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
