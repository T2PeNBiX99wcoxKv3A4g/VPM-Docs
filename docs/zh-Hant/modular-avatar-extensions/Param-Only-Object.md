# Param-Only Object

**MAEX Param-Only Object** 使用 Animator 參數控制物件的可見性，不需要 Modular Avatar Object Toggle 或手寫動畫。建置期間物件會被啟用，並加入一個 FX 圖層，在參數條件不符合時停用它。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Param-Only Object** 新增。

![MAEX Param-Only Object 檢視器](/modular-avatar-extensions/param-only-object.png)

| 欄位 | 說明 |
|-------|-------------|
| **Invert Condition** | 儲存在元件上（`reverse`）。在目前的建置流程與預覽中不會讀取此值；條件方向來自每個項目的 **Target Value**。使用 Target Value 0（或下方其中一種變體）來反轉條件。 |
| 參數清單 | 附 **+**／**-** 按鈕的可重新排序清單。空清單會顯示 **List is empty**。每個項目儲存參數名稱、類型（**Float**、**Int** 或 **Bool**）以及以對應欄位類型（float、整數或開關）繪製的 **Target Value**。 |

同一 GameObject 上所有 param-only 元件的參數會全部合併；重複的參數名稱保留第一個項目。只有當所有列出的條件都符合時，物件才可見。

**編輯器行為**

NDMF 預覽會以每個參數的預設值 0 算繪物件的預設可見性。當任何條件具有正數的 **Target Value** 時，它會隱藏 `MeshRenderer` 或 `SkinnedMeshRenderer` 代理，並尊重物件及其祖先所設定的啟用狀態。預覽由 **Param Only Object** 預覽開關控制，且不會變更場景物件的啟用狀態。

**建置行為**

`ParamOnlyObjectPass` 在 **Transforming** 階段於 Modular Avatar 之前執行，僅限 VRChat 虛擬形象。

- 每個目標物件會被啟用，讓產生的動畫能隱藏它。
- 流程會收集物件上的所有參數；沒有項目的物件會回報非致命的 **No Parameters** 錯誤並略過。缺少 GameObject 會回報 **Game Object Is Missing**。
- 它會加入 FX 圖層 **Modular Avatar EX: Param Only**（Override，權重 1），其中包含一個預設狀態，持有一個直接混合樹。每個條件是在其參數上介於共用空片段與將 `m_IsActive` 設為 0 的片段之間的 1D 混合樹。所有子項目都會依 Modular Avatar 內部的 `__ModularAvatarInternal/One` 參數加權。
- 正數的 Target Value 會在參數值 0 時隱藏物件，並在參數達到 Target Value 時顯示；Target Value 為 0 時，會在參數達到 1 時隱藏。
- FX 控制器中缺少的參數會宣告為 **Float**、預設值 0。儲存的 **Float/Int/Bool** 類型只用來為 **Target Value** 選擇檢視器編輯器。
- 若虛擬形象沒有 FX 控制器，物件會被啟用但不會產生圖層，因此它們會保持可見。

需要 VRChat 虛擬形象；該流程為 VRChat Avatar 3.0 平台註冊。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
