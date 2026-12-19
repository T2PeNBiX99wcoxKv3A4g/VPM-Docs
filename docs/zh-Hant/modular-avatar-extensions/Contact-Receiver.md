# MAEX Contact Receiver

![MAEX Contact Receiver 檢視器](/modular-avatar-extensions/contact-receiver.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver** 新增。此元件會建置成 `VRCContactReceiver`。其檢視器有 **形狀**、**篩選**、**接收器** 與 **Gizmos** 區段，在這些區段以及 **進階參數** 與 **寫入材質** 上都有 **?** 說明按鈕，皆會開啟 VRChat Contacts 說明文件。

## 形狀

形狀欄位的行為與發送器相同：**形狀類型**（**Sphere**、**Capsule** 或 **Box**）、**半徑**（除非為 Box 否則顯示）、**高度**（僅 Capsule）、**大小**（僅 Box）、**位置** 與 **旋轉**。

## 篩選

- **內容類型**：接觸接受的對象（預設 `Everything`）。
- **允許自身** 與 **允許他人**：只在 **內容類型** 包含 **Avatar** 時顯示；兩者預設皆開啟。
- **僅限本機**：預設關閉。
- **碰撞標籤**：可重新排序的清單，具有與發送器相同的建議標籤選擇器與自由文字欄位。空白的接收器會顯示警告說明方塊：「沒有碰撞標籤的接收器不會有任何作用。」

## 接收器

**接收器類型** 可選 **Constant**（預設）、**OnEnter** 或 **Proximity**。**參數** 指定由接觸驅動的參數。參數下方的資訊說明方塊會隨選取的類型改變：

- **Constant**：當有發送器位於接收器內時參數為 `1`，否則為 `0`。
- **OnEnter**：當合成速度高於 **最小速度** 時，參數為 `1` 一個影格；否則為 `0`。
- **Proximity**：參數依據發送器與接收器中心的接近程度介於 `0` 與 `1` 之間，偵測到多個發送器時使用最接近的一者。

**最小速度** 僅在 **OnEnter** 時顯示，預設為 `0.05`。**使用臉部接近度** 僅在 **Box** 時顯示，預設關閉；為盒狀啟用時，接近度提示改為描述與接收器 **+Z** 面的接近程度，而不是中心。**進階參數** 會展開 VRChat 進階參數設定。

## 寫入材質

**寫入材質** 預設關閉。啟用時，檢視器會顯示：

- **目標渲染器**：要寫入的渲染器（VRChat 元件限制最多四個）。
- **寫入相符標籤位元旗標**：切換是否寫入相符的標籤位元旗標。
- **著色器參數覆寫**：選用的著色器參數名稱。
- 說明著色器宣告的提示，接著是宣告文字：

```
#include "Packages/com.vrchat.base/ShaderLibrary/VRCContacts.cginc"

VRC_CONTACT_DECLARE(name);
```

有設定時 `name` 為著色器參數覆寫，否則為 **參數**，再否則為 `parameter`。**複製到剪貼簿** 會複製該宣告。

接收器區段底部有資訊方塊註明：參數不需要是 `VRCExpressionParameters` 的同步參數；它已經會在本機與遠端更新。如果你確實使用同步參數，請啟用 **僅限本機**。

## Gizmos

**顯示 Gizmos** 切換繪製（預設開啟）。**Gizmo 色彩** 預設為藍色，也就是 VRChat 接收器的顏色。

## 轉換為 VRCContactReceiver

建置時，流程會新增 `VRCContactReceiver`，複製相符欄位（包括接收器類型、參數、進階參數與材質寫入設定），解析 **根 Transform**（退回包裝元件的 Transform），然後移除包裝元件。如果 GameObject 已經有任何接觸元件（`ContactBase`），包裝元件會以非致命訊息略過並移除。

## 轉換既有的 VRChat 動態元件

你可以把既有的 VRChat 動態元件轉換成包裝元件，不必等到建置。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 與 `VRCContactReceiver` 上的元件內容選單提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 與 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批次項目會轉換選取範圍下的每個相符元件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 與 **Convert Contact Receivers To MAEX**。

轉換會依名稱複製 VRChat 元件的值，把 Transform 參照轉換成物件參照，並以包裝元件取代 VRChat 元件。GameObject 上對應的 Root Transform Path 包裝元件（若有）會被移除，因為包裝元件直接持有參照。當沒有可轉換的內容、物件已經有包裝元件，或物件不在虛擬形象下時，轉換會被拒絕並回報；虛擬形象外的 Transform、忽略 Transform 或碰撞體參照也會拒絕轉換，以免遺失。同一個 GameObject 已經有相符的 MAEX 包裝元件時，會以錯誤拒絕轉換。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
