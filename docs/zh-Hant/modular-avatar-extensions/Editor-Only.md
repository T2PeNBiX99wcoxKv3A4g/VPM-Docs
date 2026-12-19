# Editor Only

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

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
