# MAEX Move To Root Of Reference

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

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
