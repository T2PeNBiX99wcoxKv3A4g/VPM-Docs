# MAEX Phys Bone Collider

![MAEX Phys Bone Collider 檢視器](/modular-avatar-extensions/phys-bone-collider.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider** 新增。此元件會建置成 `VRCPhysBoneCollider`。

**根 Transform** 是檢視器最上方的物件參照。其餘部分分成三個區段：

## 全域碰撞

**全域碰撞** 使用 `AdvancedBool` 值 **False**、**True** 與 **Other**（預設 **False**）。**內容類型** 在全局碰撞為 **Other** 時顯示，而 **允許自身**／**允許他人** 在它為 **Other** 且內容類型包含 **Avatar** 時顯示。把全域碰撞從 **False** 改成其他值會將內容類型設為 **Everything**；設回 **False** 則設為 **Nothing**。兩個允許開關的預設值都是開啟。

## 形狀

| 欄位 | 控制內容 |
| --- | --- |
| **形狀類型** | **Sphere**（預設）、**Capsule** 或 **Plane**。 |
| **半徑** | 球體或膠囊半徑（預設 `0.5`）。 |
| **高度** | 膠囊高度（預設 `2`）。 |
| **位置** | 形狀的局部位置偏移（預設 `0`）。 |
| **旋轉** | 局部旋轉偏移，以歐拉角編輯（預設為單位旋轉）。 |
| **內部邊界** | 讓碰撞骨骼保持在形狀內部，而不是外部。 |
| **骨骼視為球體** | 把碰撞骨骼當成球體而不是膠囊。 |

## Gizmos

**Gizmo 色彩** 預設為綠色，也就是 VRChat 碰撞體的顏色。碰撞體形狀會使用解析後的根 Transform、旋轉偏移與最大軸向縮放在 Scene 檢視中繪製。

## 轉換為 VRCPhysBoneCollider

建置時，流程會新增 `VRCPhysBoneCollider`，複製相符欄位並解析 **根 Transform**（退回包裝元件的 Transform）。如果 GameObject 已經有 `VRCPhysBoneCollider`，包裝元件會以非致命訊息略過並移除。

## 轉換既有的 VRChat 動態元件

你可以把既有的 VRChat 動態元件轉換成包裝元件，不必等到建置。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 與 `VRCContactReceiver` 上的元件內容選單提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 與 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批次項目會轉換選取範圍下的每個相符元件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 與 **Convert Contact Receivers To MAEX**。

轉換會依名稱複製 VRChat 元件的值，把 Transform 參照轉換成物件參照，並以包裝元件取代 VRChat 元件。GameObject 上對應的 Root Transform Path 包裝元件（若有）會被移除，因為包裝元件直接持有參照。當沒有可轉換的內容、物件已經有包裝元件，或物件不在虛擬形象下時，轉換會被拒絕並回報；虛擬形象外的 Transform、忽略 Transform 或碰撞體參照也會拒絕轉換，以免遺失。同一個 GameObject 已經有相符的 MAEX 包裝元件時，會以錯誤拒絕轉換。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
