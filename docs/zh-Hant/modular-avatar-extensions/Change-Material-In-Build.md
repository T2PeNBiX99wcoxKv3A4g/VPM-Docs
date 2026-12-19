# MAEX Change Material In Build（已棄用）

![MAEX Change Material In Build 檢視器](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** 已棄用，並已從 Add Component 選單中隱藏。請改用 Modular Avatar 的 **MA Material Swap**（`ModularAvatarMaterialSwap`）：它是反應式元件，因此可搭配 Modular Avatar 的反應式物件系統運作，並可由 Modular Avatar 的 Toggle 控制。

檢視器頂端會顯示 **已棄用的元件** 提示，以及 **取代為 MA Material Swap** 按鈕。提示與按鈕由套件中可重複使用的 `MaexDeprecationNotice` UI 元素建構。按下按鈕會將每個選取的元件取代為相同 GameObject 上的 `ModularAvatarMaterialSwap`，並在同一個復原群組中移除已棄用的元件：

- **Root** 設為指向相同 GameObject 的 `AvatarObjectReference`，因此交換只會套用到該物件及其子物件。
- **Swaps** 會為每個被替換的槽新增一個項目，將目前指派給該槽的材質（`From`）對應到替換材質（`To`）。
- **Quick Swap Mode** 設為 **None**。

如果元件的 GameObject 上沒有 `Renderer`，就沒有可作為 `From` 的槽材質，按鈕會停用。

由於 `ModularAvatarMaterialSwap` 依材質資產參照而非槽索引比對，**Root** 下所有使用相同 `From` 材質的槽（以及子渲染器）都會取得相同的 `To` 材質。如果相同材質出現在多個需要不同替換的槽中，或只想變更單一槽或物件，請在取代後調整產生的交換項目；Modular Avatar 的 **MA Material Setter** 可透過 `MaterialIndex` 指定特定的渲染器槽。

現有元件仍會為了回溯相容性而繼續運作。

檢視器顯示可重新排序的材質變更清單（`MaterialChangeData` 項目），底部有新增與移除按鈕。每個項目有兩列：

- **Slot 選擇器**：下拉選單，列出目標 `Renderer` 的材質槽，格式為 `Element 0: <material name>`（沒有材質的槽則為 `Element 0: Empty`）。收合時的欄位會把選取的槽顯示為 `Element 0`。選擇槽也會把旁邊的預覽欄位填入該槽目前的材質。底層資料儲存槽索引（`MaterialIndex`）。
- **設定材質為**：替換用 `Material` 資產的 Object 欄位（不允許場景物件）。這會存成項目的 `Material`。
- 兩者之間有一個唯讀 Object 欄位，會預覽目前指派給所選槽的材質。

如果同一個物件上找不到 `Renderer`，每個項目會顯示警告 **Renderer is not assigned or found in the target component.**。元件會保存一個快取的 `Renderer` 參照，並在元件被驗證時重新整理。在沒有自訂 UI 的預製體覆寫比較中，每個項目會退回其單純儲存的槽索引與材質欄位。

## 舊版建置流程

`ChangeMaterialInBuildPass` 會在 MAEX 外掛的 **Generating** 階段套用變更（外掛程式在所有平台執行；此階段在 Modular Avatar 的 **Transforming** 階段之前）：

- 它會找出虛擬形象階層中的每個 `ModularAvatarExtensionsChangeMaterialInBuild`，包括未啟用的物件，並記錄找到的數量。
- 針對每個元件，它會以 `GetComponent<Renderer>()` 取得相同 GameObject 上的 `Renderer`。如果沒有，會回報非致命錯誤並略過該元件：
  - **Renderer Not Found**：「The change material in build component has no renderer on its object.」提示為「Put the component on the object that has the renderer you want to change.」
- 它會讀取渲染器的 `sharedMaterials` 一次，並依槽索引去除重複項目，只以 `MaterialIndex` 比較 `MaterialChangeData`。當清單中有多個項目指向同一個槽時，只使用該槽的第一個項目。
- 索引小於 `0` 或達到或超過材質槽數量的項目會回報為非致命錯誤。只會回報第一個無效項目，有效項目仍會被套用：
  - **Material Index Out Of Range**：「Material index {0} is out of range: the renderer has {1} material slots.」，其中 `{0}` 填入索引，`{1}` 填入槽數量。提示為「Pick a slot the renderer has, or add the material to it first.」
- 每個有效項目會把替換材質寫入共用材質陣列中該項目的索引位置。沒有替換材質的項目會把該槽清成沒有材質。更新後的陣列會寫回 `renderer.sharedMaterials`，因此建置後虛擬形象的渲染器會使用替換材質；專案中的來源資產與建置外的場景渲染器不會被修改。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
