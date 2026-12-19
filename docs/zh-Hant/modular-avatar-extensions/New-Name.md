# MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** 會在虛擬形象建置期間重新命名物件，同時讓動畫片段仍指向重新命名後的物件。

![MAEX New Name 檢視器](/modular-avatar-extensions/new-name.png)

檢視器有一個 **Settings** 區段，包含：

- **New Name**：要給予物件的名稱（`newName`）。其工具提示為 *「此物件的新名稱」*。若欄位留空，元件在編輯器中驗證時會填入物件目前的名稱。
- **Change in Inspector**：標籤為 **Change in Inspector** 的開關（`changeOnInspector`），工具提示為 *「在檢視器中變更名稱」*。開啟時，在編輯器中變更 **New Name** 也會立即重新命名場景物件，並記錄為可復原操作（「Change Object Name」），同時將物件與元件標記為已修改。關閉時，名稱只會在建置期間變更。

欄位下方是一列由兩個停用物件欄位組成的預覽列，顯示目前物件、一個箭頭，以及第二個欄位，其標籤為 **New Name** 的值。

建置步驟是 **Resolving** 階段中的 `NewNamePass`，位於 `MoveToRootPass` 之前，並在 `AnimatorServicesContext` 內。它會尋找虛擬形象中的每個 New Name 元件，包括停用物件。**New Name** 為空的元件會回報 *「尚未設定新名稱。」* 並被略過。對其他元件，流程會先以 `ObjectPathRemapper` 記錄物件目前的虛擬路徑，然後指派新名稱。先記錄路徑才能讓動畫片段在重新命名後繼續跟隨物件，而不是繼續指向舊路徑。元件會在 PlatformFinish 移除。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
