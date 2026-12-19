# MAEX Contact Sender

![MAEX Contact Sender 檢視器](/modular-avatar-extensions/contact-sender.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender** 新增。此元件會建置成 `VRCContactSender`。檢視器有 **形狀**、**篩選** 與 **Gizmos** 區段，形狀與篩選附有 **?** 說明按鈕，會開啟 VRChat Contacts 說明文件。

## 形狀

| 欄位 | 可見性與意義 |
| --- | --- |
| **形狀類型** | **Sphere**（預設）、**Capsule** 或 **Box**。 |
| **半徑** | 除非形狀為 **Box**，否則顯示；預設 `0.5`。 |
| **高度** | 僅在 **Capsule** 時顯示；預設 `2`。 |
| **大小** | 僅在 **Box** 時顯示；預設 `(1, 1, 1)`。 |
| **位置** | 局部位置偏移（預設 `0`）。 |
| **旋轉** | 局部旋轉偏移，以歐拉角編輯（預設為單位旋轉）。 |

## 篩選

- **內容類型**：接觸互動的對象（預設 `Everything`）。
- **僅限本機**：接觸是否僅限本機（預設關閉）。
- **碰撞標籤**：可重新排序的字串清單。每一列都有標籤選擇器，列出 VRChat 建議的標籤，並附有可輸入標籤的自由文字欄位；不符合任何建議的標籤會顯示 **Custom**。預設清單為空。

Contact Sender 沒有 **允許自身** 或 **允許他人** 欄位；那些是接收器的權限。

## Gizmos

**顯示 Gizmos** 切換 Scene 檢視中的繪製（預設開啟）。**Gizmo 色彩** 預設為黃色，也就是 VRChat 發送器的顏色。形狀會繪製在根 Transform 的空間中。

## 轉換為 VRCContactSender

建置時，流程會新增 `VRCContactSender`，複製相符欄位，解析 **根 Transform**（退回包裝元件的 Transform），然後移除包裝元件。如果 GameObject 已經有任何接觸元件（`ContactBase`），包裝元件會以非致命訊息略過並移除。

## 轉換既有的 VRChat 動態元件

你可以把既有的 VRChat 動態元件轉換成包裝元件，不必等到建置。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 與 `VRCContactReceiver` 上的元件內容選單提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 與 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批次項目會轉換選取範圍下的每個相符元件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 與 **Convert Contact Receivers To MAEX**。

轉換會依名稱複製 VRChat 元件的值，把 Transform 參照轉換成物件參照，並以包裝元件取代 VRChat 元件。GameObject 上對應的 Root Transform Path 包裝元件（若有）會被移除，因為包裝元件直接持有參照。當沒有可轉換的內容、物件已經有包裝元件，或物件不在虛擬形象下時，轉換會被拒絕並回報；虛擬形象外的 Transform、忽略 Transform 或碰撞體參照也會拒絕轉換，以免遺失。同一個 GameObject 已經有相符的 MAEX 包裝元件時，會以錯誤拒絕轉換。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
