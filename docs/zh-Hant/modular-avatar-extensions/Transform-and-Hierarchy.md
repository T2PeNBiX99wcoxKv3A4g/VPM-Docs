# Transform 與階層

本頁涵蓋從 **Modular Avatar EX** 選單加入的 transform、階層、名稱、縮放與 Animator 圖層元件：
Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control 與 MMD Layer Fix。
其中大多數是透過 **Add Component &gt; Modular Avatar EX** 加到 GameObject 上。例外是 **Layer Index Control**：它是附加到 Animator 圖層狀態機的 Animator 狀態機行為，而不是一般的 GameObject 元件。

本頁除了 Layer Index Control 以外的每個元件都衍生自共用的 `AvatarMaexComponent`。其檢視器以 UI Toolkit 繪製，區段的展開／收合狀態儲存在元件上，因此切換區段可能會將預製體實例標記為已修改。建置流程會經過 Modular Avatar 的 NDMF 管線（`io.github.ykysnk.ModularAvatarExtensions`），所有 MAEX 元件會在 PlatformFinish 再次從建置後的虛擬形象中移除。Transform Lock 與 Transform Follower 是僅限編輯器的輔助工具，完全沒有建置流程。

## MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** 會在編輯器中固定物件的局部位置、旋轉與縮放。它是 `[ExecuteInEditMode]` 輔助工具，會在 **Lock** 開啟時於每次更新寫回 transform，且不會為虛擬形象建立執行階段約束。

![MAEX Transform Lock 檢視器](/modular-avatar-extensions/transform-lock.png)

檢視器有一個可摺疊的 **Settings** 區段：

| 欄位 | 用途 |
| --- | --- |
| Lock | 總開關（`isLock`）。關閉時，元件不會更動 transform。開啟後，元件會強制使用下方數值。 |
| Position | 鎖定的局部位置（`lockPosition`）。 |
| Rotation | 鎖定的局部歐拉角（`lockRotation`）。 |
| Scale | 鎖定的局部縮放（`lockScale`）。 |
| Lock Position | 位置 X、Y、Z 的各軸開關。 |
| Lock Rotation | 旋轉 X、Y、Z 的各軸開關。 |
| Lock Scale | 縮放 X、Y、Z 的各軸開關。 |

數值上方有兩個按鈕，會將所有選取物件作為一次可復原的變更來操作：

- **Activate** 將物件目前的局部位置、局部歐拉角與局部縮放快照到欄位中，並開啟 **Lock**。
- **Zero** 將欄位重設為位置 (0, 0, 0)、旋轉 (0, 0, 0) 與縮放 (1, 1, 1)，並開啟 **Lock**。

在編輯器中，`Update` 只會對已啟用 **Lock** 的場景物件執行。它會將每個鎖定的軸與目標比較，並只在不同時寫入局部位置、旋轉或縮放，因此已鎖定的物件不會每幀被重寫。鎖定的旋轉值在比較前會環繞到 0–360，因為 `localEulerAngles` 會以該範圍讀回；這可避免負角度造成無止盡的寫入迴圈。

區段下方會顯示警告：*「'Transform Lock' 僅在編輯器中有效。若要將位置繫結到虛擬形象骨骼，請改用 'Bone Proxy'。」* 沒有建置流程：元件只會從建置後的虛擬形象中移除，因此鎖定的 transform 會是編輯器留在物件上的值，且不會留下任何執行階段行為。當繫結必須存在於建置後的虛擬形象中時，請使用 Modular Avatar Bone Proxy 或其中一個約束包裝器。

## MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** 會在編輯器中讓物件跟隨另一個物件的 transform，並提供選用的位移與各軸鎖定。與 Transform Lock 一樣，它是沒有建置流程的僅限編輯器輔助工具。

![MAEX Transform Follower 檢視器](/modular-avatar-extensions/transform-follower.png)

最上方是 **Activate** 與 **Zero**，接著是 **References** 區段與可摺疊的 **Settings** 區段。

| 欄位 | 區段 | 用途 |
| --- | --- | --- |
| Active | References | 開啟或關閉跟隨（`isActive`）。關閉時，物件會留在原地。預設為開啟。 |
| Target | References | 要跟隨的物件（`reference`，一個從虛擬形象根解析的 AvatarObjectReference）。 |
| Lock | Settings | 開啟時，位移會保持固定，元件會持續將物件驅動到這些位移。關閉時，在編輯器中移動物件會把移動重新烘入位移中，因此物件會留在你放置的位置。 |
| Position Offset | Settings | 目標局部空間中相對於目標的位移；會受到目標的旋轉與縮放影響。 |
| Rotation Offset | Settings | 套用在目標旋轉之上的歐拉旋轉位移。 |
| Scale Offset | Settings | 目標失真（世界）縮放的比例乘數。 |
| Lock Position | Settings | 位置 X、Y、Z 的各軸開關。 |
| Lock Rotation | Settings | 旋轉 X、Y、Z 的各軸開關。 |
| Lock Scale | Settings | 縮放 X、Y、Z 的各軸開關。 |
| Position Decimal Places | Settings | 位置的四捨五入小數位數，0–6，預設 4。 |
| Rotation Decimal Places | Settings | 旋轉的四捨五入小數位數，0–6，預設 4。 |
| Scale Decimal Places | Settings | 縮放的四捨五入小數位數，0–6，預設 4。 |

在編輯器中，當物件是場景物件且 **Active** 開啟時，元件會執行 `Update`。它會解析 **Target**，然後套用位移：位置為目標對 **Position Offset** 套用 `TransformPoint` 的結果，旋轉為目標旋轉乘上歐拉 **Rotation Offset**，縮放為目標失真縮放逐分量乘上 **Scale Offset**。每個結果都會四捨五入到其小數位數設定，且只在鎖定開啟的軸上寫入，而且僅在數值實際變更時寫入。旋轉比較使用角度容差，因此環繞的歐拉值不會每幀將場景標記為已修改。

當 **Lock** 關閉時，元件會偵測到物件在上次套用後被其他東西移動，並依據物件目前相對於目標的世界姿態重新計算位移。當 **Lock** 開啟時，三個位移欄位在檢視器中會停用，而鎖定軸與小數位數滑桿仍可編輯，因為它們不是位移。

按鈕行為如下：

- **Activate** 會先尋找 Bone Proxy（見下方），依據物件目前相對於目標的姿態重新計算位移，然後同時開啟 **Active** 與 **Lock**。若沒有可用的目標，則直接返回，不變更位移或旗標。
- **Zero** 會將位置與旋轉位移歸零，將縮放位移設為 (1, 1, 1)，並開啟 **Active** 與 **Lock**。

如果同一物件上有 `ModularAvatarBoneProxy` 且設有目標，元件的變更鉤子會將 Bone Proxy 的目標複製到 **Target**，並將 Bone Proxy 的附加模式設為 `AsChildKeepWorldPose`。在檢視器中，**Target** 欄位會隱藏，改為顯示資訊方塊：*「偵測到 Bone Proxy 元件。目標將跟隨 Bone Proxy 的目標。」* 否則會使用套件的物件參照選擇器顯示 **Target** 欄位。

底部會顯示警告：*「'Transform Follower' 僅在編輯器中有效。若要將位置繫結到虛擬形象骨骼，請改用 'Bone Proxy'。」* 沒有建置流程；元件會從建置後的虛擬形象中移除，而物件只會保留編輯器最後給予的 transform。

## MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** 會在虛擬形象建置時，將帶有元件的物件直接移到虛擬形象根底下。元件沒有可編輯的欄位。

![MAEX Move To Root 檢視器](/modular-avatar-extensions/move-to-root.png)

檢視器會顯示唯讀的 **New Path** 欄位。它會顯示 `<avatar root name>/<object name>`，若物件同時有 **MAEX New Name** 元件且其 **New Name** 非空，則改為顯示該新名稱。檢視器開啟期間，路徑會定期重新整理。

建置步驟在 **Resolving** 階段中執行，位於 `MoveToRootPass` 內、New Name 步驟之後，並在 NDMF 的 `AnimatorServicesContext` 中。該流程會尋找虛擬形象中的每個 **Move To Root** 元件，包括停用物件上的元件。對每個元件：

- 若物件的父物件已經是虛擬形象根，則不執行任何動作。
- 否則流程會以 `ObjectPathRemapper` 記錄物件目前的虛擬路徑，讓以該物件為目標的動畫片段繼續跟隨它，然後將物件重新父化到虛擬形象根。物件會保留其世界位置。

元件本身會在 PlatformFinish 移除。對應的 **Move To Root Of Reference** 元件由同一個流程處理（見下方）。

## MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** 會在虛擬形象建置期間，將 **Target** 參照所指名的物件直接移到虛擬形象根底下。它可以位於虛擬形象中的任何位置；移動的是被參照的物件。

![MAEX Move To Root Of Reference 檢視器](/modular-avatar-extensions/move-to-root-of-reference.png)

檢視器會顯示 **References** 區段，包含：

- **Target**：父物件應移到虛擬形象根的物件，儲存為 AvatarObjectReference 路徑。
- **New Path**：唯讀的 `<avatar root name>/<target name>` 預覽（沒有目標可解析時為 `None`）。
- 說明方塊：未設定目標時顯示 *「請選擇應移到虛擬形象根的物件。」*，設定目標路徑後顯示 *「此物件將被移到虛擬形象根：'{0}'」*，並顯示參照路徑。

建置步驟是 **Resolving** 階段中 `MoveToRootPass` 的一部分，位於 New Name 之後，並在 `AnimatorServicesContext` 內。對虛擬形象中的每個 Move To Root Of Reference 元件（包括停用的）：

- 空白或缺少的參照路徑會回報 **Invalid Reference Path** 錯誤並略過該元件。
- 路徑會從虛擬形象根以 `AvatarRootTransform.Find` 查找。若找不到任何東西，會回報 **Reference Path Not Found** 錯誤（「在路徑 '{0}' 找不到任何東西。」）並略過該元件。
- 否則會為動畫路徑重映射器記錄被參照物件目前的虛擬路徑，並將該物件重新父化到虛擬形象根。

與 Move To Root 一樣，元件會在 PlatformFinish 從建置後的虛擬形象中移除。其參照會從記錄的路徑解析，因此請讓參照指向虛擬形象內的物件。

## MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** 會在虛擬形象建置期間重新命名物件，同時讓動畫片段仍指向重新命名後的物件。

![MAEX New Name 檢視器](/modular-avatar-extensions/new-name.png)

檢視器有一個 **Settings** 區段，包含：

- **New Name**：要給予物件的名稱（`newName`）。其工具提示為 *「此物件的新名稱」*。若欄位留空，元件在編輯器中驗證時會填入物件目前的名稱。
- **Change in Inspector**：標籤為 **Change in Inspector** 的開關（`changeOnInspector`），工具提示為 *「在檢視器中變更名稱」*。開啟時，在編輯器中變更 **New Name** 也會立即重新命名場景物件，並記錄為可復原操作（「Change Object Name」），同時將物件與元件標記為已修改。關閉時，名稱只會在建置期間變更。

欄位下方是一列由兩個停用物件欄位組成的預覽列，顯示目前物件、一個箭頭，以及第二個欄位，其標籤為 **New Name** 的值。

建置步驟是 **Resolving** 階段中的 `NewNamePass`，位於 `MoveToRootPass` 之前，並在 `AnimatorServicesContext` 內。它會尋找虛擬形象中的每個 New Name 元件，包括停用物件。**New Name** 為空的元件會回報 *「尚未設定新名稱。」* 並被略過。對其他元件，流程會先以 `ObjectPathRemapper` 記錄物件目前的虛擬路徑，然後指派新名稱。先記錄路徑才能讓動畫片段在重新命名後繼續跟隨物件，而不是繼續指向舊路徑。元件會在 PlatformFinish 移除。

## MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** 會在編輯器中與建置期間將物件放置在虛擬形象的視角位置。它需要 VRChat SDK 基礎套件（`MAEX_VRCSDK3_BASE`）；未安裝該 SDK 時，元件不存在。

![MAEX View Position 檢視器](/modular-avatar-extensions/view-position.png)

未指派虛擬形象描述元時，檢視器頂端會顯示錯誤說明方塊：*「請在虛擬形象根加入虛擬形象描述元。」* 元件在編輯器中驗證時，會自行從此物件上方的虛擬形象根尋找虛擬形象描述元；沒有需要填寫的描述元欄位。下方 **Settings** 區段包含 **Lock**，這是決定哪些世界位置軸跟隨視角位置的各軸 X/Y/Z 開關（預設全部開啟）。底部的資訊方塊顯示 *「此物件將跟隨視角位置。」*

在編輯器中，`Update` 會在編輯模式下的場景物件上執行（播放模式下不執行）。若找到虛擬形象描述元，它會計算虛擬形象描述元的 `ViewPosition` 在世界空間中的位置，並在 **Lock** 位元開啟的軸上將物件的世界位置移到該處，僅在變更時寫入 transform。

建置步驟是 **Generating** 階段中的 `ViewPositionPass`，僅對 VRChat Avatar 3.0 建置（`VRChatAvatar30`）啟用，且僅在存在 VRChat SDK 基礎套件時編譯。若虛擬形象有任何 View Position 元件，但虛擬形象根上沒有 `VRC_AvatarDescriptor`，會回報 **Avatar Descriptor Not Found** 錯誤並停止。否則它會計算描述元的視角位置，並將每個 View Position 元件 transform 的世界位置設為該點。各軸 **Lock** 只影響編輯器預覽：建置會寫入完整的世界位置。元件會在 PlatformFinish 移除。

## MAEX World Scale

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

## MAEX Layer Index Control

**Layer Index Control** 是 Animator 狀態機行為，而不是 GameObject 元件：請透過 Animator 圖層狀態機上的 **Add Behaviour** 選單加入，而不是 **Add Component**。它會在虛擬形象建置所處理的控制器中，將該圖層移到指定的索引。其類別是 `StateMachineBehaviour`，因此會由其建置流程消耗並移除，而不是由 PlatformFinish 元件清理處理。

![MAEX Layer Index Control 檢視器](/modular-avatar-extensions/layer-index-control.png)

檢視器（當選取某圖層的行為時，也會內嵌於 Unity 的 Animator 狀態機檢視器中）包含：

| 控制項 | 用途 |
| --- | --- |
| Move to Top | 將 **Layer Index** 設為 0。 |
| Move Up | 遞減 **Layer Index**，最小停在 0。 |
| Move Down | 遞增 **Layer Index**。 |
| Layer Index | 建置期間要將此圖層移到的圖層索引（0 是最上層圖層）。 |

三個按鈕會記錄復原，並套用到每個選取的控制項。資訊方塊顯示 *「建置期間，此行為附加的動畫圖層會移到所選的圖層索引。」* 下方的提示顯示 *「請將此行為附加到圖層的狀態機。索引 0 是最上層圖層；超出圖層數量的索引會被夾到最接近的有效索引。」*

建置流程是 `LayerIndexControlPass`，在 **Optimizing** 階段於 **Modular Avatar 之後**執行。它僅為 VRChat 虛擬形象（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）編譯與啟用，並使用 `AnimatorServicesContext`。對 Modular Avatar 建置的每個不同控制器：

- 它會掃描每個圖層的狀態機尋找 `ModularAvatarExtensionsLayerIndexControl` 行為。若一個圖層有多個，會記錄非致命的 **Multiple Layer Index Controls** 訊息，並只使用第一個。
- 要求的索引會夾到控制器的有效圖層範圍。若兩個受控制的圖層要求相同的目標索引，後者會被略過並記錄非致命的 **Duplicate Layer Index** 訊息。
- 受控制的圖層會放在其要求的索引。所有未受控制的圖層會依原本的相對順序填入剩餘位置。
- 最後，每個 Layer Index Control 行為都會從圖層的狀態機中移除並銷毀，因此建置後的控制器中不會留下任何行為。

## MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** 會修正 Modular Avatar 的 MMD 圖層順序，並寫入使用者命名的參數以回報虛擬形象是否處於 MMD 世界。它只在 Modular Avatar 為虛擬形象建立 MMD 圖層時套用。

![MAEX MMD Layer Fix 檢視器](/modular-avatar-extensions/mmd-layer-fix.png)

檢視器有兩個區段與一個提示：

- **Behaviour**：資訊方塊顯示 *「建置期間，Modular Avatar MMD Control 圖層與 Merge Blend Tree 圖層會被移到圖層索引 2 與 3。缺少的圖層會以虛擬圖層填補，讓索引保持穩定。」*
- **MMD Parameters**：可重新排序的參數項目清單，底部有新增／移除。每一列有一個名稱欄位，以及選擇 Float、Int 或 Bool 的類型欄位。清單支援套件的右鍵選單（Remove、Duplicate、Move Up、Move Down）。其資訊方塊顯示 *「虛擬形象不在 MMD 世界時每個參數為 1，在 MMD 世界時為 0。無論設定何種類型，它都會以 float 加入 FX 控制器，因為狀態是以 float 曲線寫入。」*
- 區段下方的提示顯示 *「僅在 Modular Avatar 為此虛擬形象建立 MMD 圖層時套用。」*

建置步驟是 `MmdLayerFixPass`，在 **Optimizing** 階段於 **Modular Avatar 之後**執行，僅為 VRChat 虛擬形象（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）編譯與啟用，並使用 `AnimatorServicesContext`。

該流程會收集虛擬形象中的每個 MMD Layer Fix 元件，包括停用物件上的。若沒有任何元件則返回。接著它會讀取建置後的 FX 控制器，並在其圖層中搜尋：

- `Modular Avatar: MMD Control`（Modular Avatar 的 MMD 控制圖層，其動作片段會偵測 MMD 世界）。
- `ModularAvatar: Merge Blend Tree`（Modular Avatar 的合併混合樹圖層）。

若沒有 FX 控制器，或兩個圖層都找不到，會回報非致命的 **MMD Layers Not Found** 錯誤並返回。否則：

- **Parameters**：虛擬形象中所有 MMD Layer Fix 元件的參數項目會合併；空白名稱會被忽略，跨元件重複的名稱只會寫入一次。當 MMD Control 圖層存在時，每個具名參數會在 FX 控制器中設為 **Float**、預設值 0（即使其列為 Int 或 Bool，也即使控制器已有該參數），並將值為 1 的常數 float 曲線加入 MMD Control 圖層的偵測動作片段中。因此該參數在控制圖層執行時讀為 1，而在 MMD 世界中 Modular Avatar 的圖層關閉時回到 0。若 MMD Control 圖層沒有動作片段，會記錄非致命的 **MMD Detection Clip Not Found** 錯誤且不寫入任何參數。若有列出參數但缺少 MMD Control 圖層，會記錄非致命的 **MMD Control Layer Not Found** 錯誤。
- **圖層順序**：當 MMD Control 圖層目前位於索引 2 以下（索引大於 2）時，會移到圖層索引 2；當 Merge Blend Tree 圖層目前位於索引 3 以上時，會移到索引 3。需要填補空隙以達到那些索引時，流程會插入名為 `Modular Avatar EX: MMD Dummy` 的虛擬圖層，並帶有自己的虛擬 Bool 參數，讓固定索引保持穩定。已在正確順序的圖層會留在原位。

元件本身會在 PlatformFinish 從建置後的虛擬形象中移除。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [反應式物件](./Reactive-Objects.md)
- [動態](./Dynamics.md)
