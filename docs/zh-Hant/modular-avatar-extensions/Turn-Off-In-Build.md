# Turn Off In Build

**MAEX Turn Off In Build** 會在虛擬形象建置期間停用其 GameObject。它是 **Turn On In Build** 的反向操作。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** 新增。

![MAEX Turn Off In Build 檢視器](/modular-avatar-extensions/turn-off-in-build.png)

在 **Settings** 底下有相同的欄位：**Is Early**（預設關閉）與 **Preview**（預設開啟）。資訊方塊顯示：*此物件將在虛擬形象建置過程中停用。*

**編輯器行為**

**Turn On or Off** 預覽會在物件或任何祖先以 **Preview** 開啟狀態關閉時隱藏渲染器。與 **Turn On In Build** 一樣，同一物件上的 **Turn On In Build** 會勝過此元件，而開啟子物件不會覆蓋停用的父物件。

**建置行為**

它使用與 **Turn On In Build** 相同的兩個流程。**Is Early** 開啟時，物件會在 **Generating** 階段於 Modular Avatar 之前停用；關閉時，物件會在 **Transforming** 階段於 Modular Avatar 之後停用。兩種情況下，搜尋都包含停用物件。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
