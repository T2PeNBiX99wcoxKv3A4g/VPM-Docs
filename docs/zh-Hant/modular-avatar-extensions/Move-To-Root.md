# MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** 會在虛擬形象建置時，將帶有元件的物件直接移到虛擬形象根底下。元件沒有可編輯的欄位。

![MAEX Move To Root 檢視器](/modular-avatar-extensions/move-to-root.png)

檢視器會顯示唯讀的 **New Path** 欄位。它會顯示 `<avatar root name>/<object name>`，若物件同時有 **MAEX New Name** 元件且其 **New Name** 非空，則改為顯示該新名稱。檢視器開啟期間，路徑會定期重新整理。

建置步驟在 **Resolving** 階段中執行，位於 `MoveToRootPass` 內、New Name 步驟之後，並在 NDMF 的 `AnimatorServicesContext` 中。該流程會尋找虛擬形象中的每個 **Move To Root** 元件，包括停用物件上的元件。對每個元件：

- 若物件的父物件已經是虛擬形象根，則不執行任何動作。
- 否則流程會以 `ObjectPathRemapper` 記錄物件目前的虛擬路徑，讓以該物件為目標的動畫片段繼續跟隨它，然後將物件重新父化到虛擬形象根。物件會保留其世界位置。

元件本身會在 PlatformFinish 移除。對應的 **Move To Root Of Reference** 元件由同一個流程處理（見下方）。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
