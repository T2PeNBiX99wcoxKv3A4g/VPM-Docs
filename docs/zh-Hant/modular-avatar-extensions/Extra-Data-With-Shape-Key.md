# MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key 檢視器](/modular-avatar-extensions/extra-data-with-shape-key.png)

此元件為 **MAEX Icon Generator Of Reference** 儲存形狀鍵值。它有一個可重新排序的清單 **Shape Key Values**，每個項目都是一個 `ShapeKeyValueReference`：

- **Reference** —— 指向應設定混合形狀之物件的 `AvatarObjectReference`。
- **Shape Key Name** —— 從參照物件上的 `SkinnedMeshRenderer` 讀取混合形狀名稱的下拉選單。當參照未解析到具有混合形狀的渲染器時下拉選單停用，沒有形狀時以紅色顯示 **Empty**，而當網格已不再包含該形狀時，儲存的名稱會以紅色顯示。
- **Value** —— 在算繪前套用到渲染器複本的混合形狀權重。只有正值會被套用。

只有當參照的物件也列在擁有它的產生器的 **Object References** 清單中時，項目才會被使用。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Icon Generator](./Icon-Generator.md)
