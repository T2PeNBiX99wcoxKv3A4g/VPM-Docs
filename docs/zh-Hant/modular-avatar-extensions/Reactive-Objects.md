# 反應式物件

**Modular Avatar EX** 選單新增反應式與建置狀態元件，會在建置時或編輯時變更 GameObject 的啟用狀態。它們涵蓋由虛擬形象參數驅動的條件、在建置時開啟或關閉物件、將僅限編輯器的輔助物件排除在建置之外，以及在編輯時暫時停用約束。

所有這些元件都從 **Add Component &gt; Modular Avatar EX &gt; ...** 新增，並在建置結束時從虛擬形象中移除。

## Param-Only Object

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

## Local Only Object

**MAEX Local Only Object** 是預設的 param-only 元件，會在本機玩家檢視虛擬形象時顯示物件。它只有 **Invert Condition** 開關。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** 新增。

![MAEX Local Only Object 檢視器](/modular-avatar-extensions/local-only-object.png)

它會產生參數 `IsLocal`：

| Invert Condition | 產生的條件 | 行為 |
|------------------|---------------------|----------|
| Off | `IsLocal = 1`（true） | 在預設值 0 時隱藏，在 `IsLocal` 為 1（本機玩家）時顯示。 |
| On | `IsLocal = 0`（false） | 在 `IsLocal` 為 0 時顯示，在 `IsLocal` 為 1 時隱藏。 |

與可設定的元件不同，開關會轉換為產生的 Target Value。它使用與 **Param-Only Object** 相同的 `ParamOnlyObjectPass` 與預覽：物件在建置時被啟用，條件寫入 **Modular Avatar EX: Param Only** FX 圖層，且元件僅限 VRChat 虛擬形象。

## Friends-Only Object

**MAEX Friends-Only Object** 是預設的 param-only 元件，由檢視者是否在好友清單中的狀態控制。它只有 **Invert Condition** 開關。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** 新增。

![MAEX Friends-Only Object 檢視器](/modular-avatar-extensions/friends-only-object.png)

它會產生參數 `IsOnFriendsList`：

| Invert Condition | 產生的條件 | 行為 |
|------------------|---------------------|----------|
| Off | `IsOnFriendsList = 1`（true） | 在預設值 0 時隱藏，在 `IsOnFriendsList` 為 1 時顯示。 |
| On | `IsOnFriendsList = 0`（false） | 在 `IsOnFriendsList` 為 0 時顯示，在 `IsOnFriendsList` 為 1 時隱藏。 |

它共用 **Param-Only Object** 的建置流程、產生的 FX 圖層、預覽行為與 VRChat 虛擬形象需求。

## Preview Mode-Only Object

**MAEX Preview Mode-Only Object** 是預設的 param-only 元件，由 `PreviewMode` 參數控制。它只有 **Invert Condition** 開關。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Preview Mode-Only Object** 新增。

![MAEX Preview Mode-Only Object 檢視器](/modular-avatar-extensions/preview-mode-only-object.png)

它會產生參數 `PreviewMode`：

| Invert Condition | 產生的條件 | 行為 |
|------------------|---------------------|----------|
| Off | `PreviewMode = 1`（true） | 在預設值 0 時隱藏，在 `PreviewMode` 為 1 時顯示。 |
| On | `PreviewMode = 0`（false） | 在 `PreviewMode` 為 0 時顯示，在 `PreviewMode` 為 1 時隱藏。 |

它共用 **Param-Only Object** 的建置流程、產生的 FX 圖層、預覽行為與 VRChat 虛擬形象需求。

## Turn On In Build

**MAEX Turn On In Build** 會在虛擬形象建置期間啟用其 GameObject。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build** 新增。

![MAEX Turn On In Build 檢視器](/modular-avatar-extensions/turn-on-in-build.png)

在 **Settings** 底下：

| 欄位 | 預設值 | 說明 |
|-------|---------|-------------|
| **Is Early** | 關閉 | 在 Modular Avatar 執行之前，於 Generating 階段套用變更。 |
| **Preview** | 開啟 | 也在編輯器中套用變更。 |

資訊方塊顯示：*此物件將在虛擬形象建置過程中啟用。*

**編輯器行為**

**Turn On or Off** NDMF 預覽會從渲染器往上走到虛擬形象根，計算每個渲染器的可見狀態。在每個物件上，它會從設定的啟用狀態開始，先套用 **Preview** 開啟的 **Turn Off In Build**，再套用 **Preview** 開啟的 **Turn On In Build**。因此在同一物件上，開啟會勝過關閉。停用的祖先仍會隱藏其下的所有東西。只有 `MeshRenderer` 與 `SkinnedMeshRenderer` 代理會受影響；場景物件不會被修改，且 **Preview** 關閉的元件會被忽略。

**建置行為**

兩個 turn-in-build 元件由兩個流程處理，用來設定 GameObject 的啟用狀態：

- **Is Early** 開啟：在 **Generating** 階段於 Modular Avatar 讀取虛擬形象啟用狀態之前執行 `TurnInBuildEarlyPass`。
- **Is Early** 關閉：在 **Transforming** 階段於 Modular Avatar 執行之後執行 `TurnInBuildDelayPass`。

每個流程都會尋找虛擬形象根底下的元件，包括停用物件。在單一流程中，**Turn Off** 元件會先套用，**Turn On** 元件其次，因此同時帶有兩者的物件最後會處於啟用狀態。只有在 GameObject 目前狀態不同時才會變更。這些流程在所有平台上執行，不只是 VRChat 虛擬形象。

## Turn Off In Build

**MAEX Turn Off In Build** 會在虛擬形象建置期間停用其 GameObject。它是 **Turn On In Build** 的反向操作。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** 新增。

![MAEX Turn Off In Build 檢視器](/modular-avatar-extensions/turn-off-in-build.png)

在 **Settings** 底下有相同的欄位：**Is Early**（預設關閉）與 **Preview**（預設開啟）。資訊方塊顯示：*此物件將在虛擬形象建置過程中停用。*

**編輯器行為**

**Turn On or Off** 預覽會在物件或任何祖先以 **Preview** 開啟狀態關閉時隱藏渲染器。與 **Turn On In Build** 一樣，同一物件上的 **Turn On In Build** 會勝過此元件，而開啟子物件不會覆蓋停用的父物件。

**建置行為**

它使用與 **Turn On In Build** 相同的兩個流程。**Is Early** 開啟時，物件會在 **Generating** 階段於 Modular Avatar 之前停用；關閉時，物件會在 **Transforming** 階段於 Modular Avatar 之後停用。兩種情況下，搜尋都包含停用物件。

## Editor Only

**MAEX Editor Only** 標記一個編輯器輔助物件，並從建置中移除其 bone proxy 與約束。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Editor Only** 新增。

![MAEX Editor Only 檢視器](/modular-avatar-extensions/editor-only.png)

元件沒有欄位，只有一個資訊方塊：*此物件會標記為僅限編輯器，所有 bone proxy 與約束都會被移除。若希望此物件在建置期間被移除，請將其標籤改為 'EditorOnly'。*

**建置行為**

`EditorOnlyPass` 在 **Generating** 階段於 Modular Avatar 之前執行。對虛擬形象根底下的每個 **MAEX Editor Only**（包括停用物件），它會從同一個 GameObject 移除這些元件：

- Modular Avatar 的 `ModularAvatarBoneProxy`
- 此套件的約束包裝器（`ModularAvatarExtensionsConstraintBase`）
- VRChat 約束元件（`VRCConstraintBase`），當存在 VRChat SDK 時
- Unity 約束元件（`IConstraint`），例如內建約束

流程不會刪除 GameObject、其子物件或其渲染器，也不會變更其標籤。若物件應從建置中移除，請為它加上 `EditorOnly` 標籤。

## Constraint Disabler

**MAEX Constraint Disabler** 會在編輯時關閉約束，並在建置期間重新開啟，因此約束在編輯器中不會移動物件，但在建置後的虛擬形象中仍會運作。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler** 新增。選單項目 **GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** 會為選取 GameObject 及其子物件上找到的每個約束新增一個，略過已經有的物件；沒有約束或全部都已涵蓋時會顯示對話框。

![MAEX Constraint Disabler 檢視器](/modular-avatar-extensions/constraint-disabler.png)

在 **Settings** 底下：

| 欄位 | 預設值 | 說明 |
|-------|---------|-------------|
| **Constraint** | 自動填入 | 要停用的約束元件。若為空，元件驗證時會選取同一 GameObject 上的第一個約束。 |
| **Is Active** | 開啟 | 關閉時，停用器不執行任何動作，並在建置中保留約束在編輯器中的設定。 |

資訊方塊顯示：*約束會在建置前停用，並在建置期間再次啟用。*

**編輯器行為**

當元件在非播放模式下驗證或編輯且 **Is Active** 開啟時，它會停用目標約束：VRChat 約束的 `IsActive` 設為 false、此套件約束包裝器的 `isActive` 設為 false，而 Unity 約束的 `constraintActive` 屬性設為 false。這會阻止約束在虛擬形象組裝期間求解並寫入 transform。欄位接受 **Constraint** 元件，若指派的元件不受支援，會顯示驗證錯誤 **The target component is not a constraint component**；當有效的約束位於同一 GameObject 且是該處唯一的約束時，欄位會隱藏。

**建置行為**

`ConstraintDisablerPass` 在 **Generating** 階段執行，僅限 VRChat 虛擬形象，且在約束包裝器轉換之前。

- **Is Active** 關閉的停用器會被略過。
- 缺少目標會回報錯誤 **Constraint Not Found**（*找不到約束元件。*）。
- VRChat 約束以 `IsActive = true` 啟用、套件約束包裝器以 `isActive = true` 啟用、Unity 約束透過其啟用屬性以 `constraintActive = true` 啟用。
- 任何其他元件類型會回報 **Unknown Constraint Type**（*目標元件不是約束元件。*）。

由於該流程在轉換流程之前執行，在此還原的包裝器會在建置後的虛擬形象中成為啟用的約束。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [約束](./Constraints.md)
