# Dynamics（動態元件）

Dynamics 元件是 VRChat PhysBone 與 Contact 的編輯階段包裝元件。把包裝元件加到虛擬形象、在檢視器中設定，NDMF 建置就會在同一個 GameObject 上把它轉換成對應的 VRChat 元件。包裝元件把每個 Transform 都存成 `AvatarObjectReference`，因此當你移動或編輯虛擬形象時，參照會跟隨它們指向的物件。包裝元件本身會從建置後的虛擬形象中移除。

Phys Bone 與 Contact 包裝元件只有在安裝 VRChat SDK 基礎套件（`com.vrchat.base`，定義 `MAEX_VRCSDK3_BASE`）時才會被編譯與轉換，且轉換流程會針對 VRChat Avatar 3.0 建置執行。轉換會在 Modular Avatar 之前的 NDMF **Generating** 階段執行，並且先轉換碰撞體再轉換 Phys Bone，讓 Phys Bone 能解析其碰撞體清單。元件值與預設值都與對應的 VRChat 元件相同，因此建置時會依名稱把它們複製過去。

四個 **Root Transform Path** 元件已棄用。現有元件在建置時仍然可以運作，但已從 Add Component 選單中隱藏；其檢視器提供按鈕以取代為對應的 MAEX 動態元件包裝器。

## MAEX Phys Bone

![MAEX Phys Bone 檢視器](/modular-avatar-extensions/phys-bone.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone** 新增。此元件會建置成 `VRCPhysBone`。

最上方是 **版本**，提供 VRChat PhysBone 演算法版本（預設為 `Version_1_1`，`Version_1_0` 是較舊版本）。變更版本會開啟警告對話框，說明可能需要調整數值；對話框有 **開啟說明文件** 與 **繼續** 按鈕。版本旁的問號會開啟 PhysBone 版本說明文件。區段標題也附有 **?** 按鈕，會開啟對應的 VRChat PhysBone 說明文件章節。

### 預覽

**預覽** 區段會在編輯器中執行 Phys Bone，而不需進入播放模式。停止時按鈕顯示 **開始預覽**，執行中則顯示 **停止預覽**，而 **套用位置** 在預覽執行期間啟用。每個選取的 Phys Bone 都可以一起預覽。

- **開始預覽**／**停止預覽** 會開始或停止所選包裝元件的模擬。
- 執行期間，可在 Scene 檢視中拖曳骨骼來拉扯它；放開時按住 **Shift** 可讓它保持在拖曳後的姿勢。
- **停止預覽** 會把每根骨骼還原成原始 Transform。
- **套用位置** 會把骨骼目前的姿勢保留為一次可復原的變更，並停止預覽。

預覽會在指令碼重新載入或進入播放模式時自動停止。

### Transform

| 欄位 | 控制內容 |
| --- | --- |
| **根 Transform** | 骨骼鏈根骨骼的物件參照。 |
| **忽略 Transform** | 可重新排序的物件參照清單，這些物件會從骨骼鏈中排除。 |
| **忽略其他 Phys Bone** | 忽略虛擬形象上其他 Phys Bone 的根。預設開啟。 |
| **端點位置** | 末端骨骼的選用端點偏移。 |
| **多子物件類型** | 具有多個子物件時分支的處理方式：**忽略**、**第一個** 或 **平均**。 |

### 作用力

**積分類型** 可選 **簡化** 或 **進階**。**拉力**、**彈力**、**剛度**、**重力**、**重力衰減** 與 **不動性** 都以 `0`–`1` 滑桿搭配輸入框顯示。**不動類型** 可選 **所有運動** 或 **世界**。預設作用力為拉力、彈力與剛度 `0.2`；重力與不動性從 `0` 開始。

### 限制

**限制類型** 可選 **無**、**角度**、**極性** 或 **鉸鏈**，預設為 **無**。**最大角度 X** 與 **最大角度 Z** 是從 `45` 開始的 `0`–`180` 滑桿。**限制旋轉** 與 **靜態凍結軸** 是 `Vector3` 欄位。

### 碰撞

**半徑** 是骨骼鏈的碰撞半徑（預設 `0`）。**允許碰撞** 是 `AdvancedBool`，值為 **False**、**True** 與 **Other**。巢狀的 **碰撞篩選** 區段包含 **允許自身**、**允許他人** 與 **內容類型**；當 **允許碰撞** 為 **Other** 時顯示，而兩個允許開關只在 **內容類型** 包含 **Avatar** 時另外顯示。**內容類型** 提供 **Nothing**、**Avatar**、**World**、**Avatar + World**、**Everything** 與 **Custom**。

**碰撞體** 是可重新排序的物件參照清單。建置時，每個參照會解析到該物件上的 `VRCPhysBoneColliderBase`；沒有目標或沒有碰撞體元件的參照會略過並記錄訊息。允許碰撞預設為 **True**，篩選器允許自身與他人以及所有內容類型。

### 拉伸與壓縮

**拉伸運動** 是 `0`–`1` 滑桿；**最大拉伸** 是浮點數（預設 `0`）；**最大壓縮** 是 `0`–`1` 滑桿（預設 `0`）。

### 抓取與擺姿

**允許抓取** 與 **允許擺姿** 是 `AdvancedBool` 欄位，預設皆為 **True**。各自有巢狀的篩選區段（**抓取篩選**、**姿態篩選**），會在權限為 **Other** 時出現，內容包含 **允許自身** 與 **允許他人**。**抓取移動** 是從 `0` 到 `1` 的滑桿（預設 `0.5`），**吸附至手部** 是開關（預設關閉）。

### 選項

- **參數**：選用的 Phys Bone 參數名稱（預設空白）。
- **受動畫控制**：只有在受此元件影響的骨骼 Transform 有動畫時才啟用。開關下方的警告說明方塊提醒保持關閉對效能較好。
- **停用時重設**：停用時重設 Phys Bone。

### 可製作動畫的曲線

每個可製作動畫的值旁邊都有一個小 **C** 按鈕（在拉力、彈力、半徑與最大角度等數值列上，有曲線時會變成 **X**）。按下 **C** 會新增預設的常數曲線並在下方顯示曲線列；按下 **X** 會移除曲線。針對 **限制旋轉**，會顯示三條標示為 **XYZ** 的曲線。空白的曲線表示使用單純的欄位值。

### Gizmos

**顯示 Gizmos** 切換 Scene 檢視中的繪製。**Gizmo 色彩** 預設為白色，**骨骼不透明度** 與 **限制不透明度** 預設為 `0.5`。Gizmo 會像 VRChat 元件一樣繪製骨骼鏈——骨骼線、碰撞膠囊、限制形狀與 Phys Bone 使用的碰撞體——並沿著骨骼鏈套用半徑與限制曲線。

### 轉換為 VRCPhysBone

建置時，流程會在 GameObject 上新增 `VRCPhysBone`，依名稱複製相符欄位（包括 **參數**、曲線、篩選器與 Gizmo 設定），把 **根 Transform** 解析成 Transform（若參照沒有解析到任何東西，則退回包裝元件自己的 Transform），解析 **忽略 Transform**，並把每個 **碰撞體** 項目解析成 `VRCPhysBoneColliderBase`。如果解析後缺少碰撞體，建置會記錄非致命訊息。如果 GameObject 已經有 `VRCPhysBone`，包裝元件會以非致命訊息略過並移除。

## MAEX Phys Bone Collider

![MAEX Phys Bone Collider 檢視器](/modular-avatar-extensions/phys-bone-collider.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider** 新增。此元件會建置成 `VRCPhysBoneCollider`。

**根 Transform** 是檢視器最上方的物件參照。其餘部分分成三個區段：

### 全域碰撞

**全域碰撞** 使用 `AdvancedBool` 值 **False**、**True** 與 **Other**（預設 **False**）。**內容類型** 在全局碰撞為 **Other** 時顯示，而 **允許自身**／**允許他人** 在它為 **Other** 且內容類型包含 **Avatar** 時顯示。把全域碰撞從 **False** 改成其他值會將內容類型設為 **Everything**；設回 **False** 則設為 **Nothing**。兩個允許開關的預設值都是開啟。

### 形狀

| 欄位 | 控制內容 |
| --- | --- |
| **形狀類型** | **Sphere**（預設）、**Capsule** 或 **Plane**。 |
| **半徑** | 球體或膠囊半徑（預設 `0.5`）。 |
| **高度** | 膠囊高度（預設 `2`）。 |
| **位置** | 形狀的局部位置偏移（預設 `0`）。 |
| **旋轉** | 局部旋轉偏移，以歐拉角編輯（預設為單位旋轉）。 |
| **內部邊界** | 讓碰撞骨骼保持在形狀內部，而不是外部。 |
| **骨骼視為球體** | 把碰撞骨骼當成球體而不是膠囊。 |

### Gizmos

**Gizmo 色彩** 預設為綠色，也就是 VRChat 碰撞體的顏色。碰撞體形狀會使用解析後的根 Transform、旋轉偏移與最大軸向縮放在 Scene 檢視中繪製。

### 轉換為 VRCPhysBoneCollider

建置時，流程會新增 `VRCPhysBoneCollider`，複製相符欄位並解析 **根 Transform**（退回包裝元件的 Transform）。如果 GameObject 已經有 `VRCPhysBoneCollider`，包裝元件會以非致命訊息略過並移除。

## Root Transform Path 元件（已棄用）

四個 **Root Transform Path** 元件已棄用，因為 MAEX 動態元件包裝器現在會自行將每個變換儲存為 `AvatarObjectReference`。現有元件在建置時仍然可以運作，但已從 Add Component 選單中隱藏；其檢視器提供按鈕以取代為對應的 MAEX 包裝器。

| 已棄用的元件 | 取代為 | 參照的 VRChat 元件 |
| --- | --- | --- |
| `ModularAvatarExtensionsPhysBoneRootTransformPath` | **MAEX Phys Bone** | `VRCPhysBone` |
| `ModularAvatarExtensionsPhysBoneColliderRootTransformPath` | **MAEX Phys Bone Collider** | `VRCPhysBoneCollider` |
| `ModularAvatarExtensionsContactSenderRootTransformPath` | **MAEX Contact Sender** | `VRCContactSender` |
| `ModularAvatarExtensionsContactReceiverRootTransformPath` | **MAEX Contact Receiver** | `VRCContactReceiver` |

檢視器會在舊版 **參照** 區段上方顯示 **已棄用的元件** 提示與 **取代為 MAEX ...** 按鈕。按下按鈕會在同一個復原群組中取代每個選取的元件：

- 如果物件上有對應的 VRChat 元件（`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 或 `VRCContactReceiver`），其設定與 Transform 參照會遷移到新的 MAEX 包裝器，並移除該 VRChat 元件。
- 如果物件上沒有對應的 VRChat 元件，則會在相同 GameObject 上建立一個使用預設值的新 MAEX 包裝器。
- 路徑元件的 **根 Transform** 參照會成為包裝器的 **根 Transform**。對於 Phys Bone，如果啟用了 **忽略 Transform** 或 **碰撞體**，其參照清單會取代包裝器的 `ignoreTransforms` 或 `colliders` 清單。
- 移除已棄用的元件。

當目標物件已有對應的 MAEX 包裝器、VRChat 元件不在虛擬形象下，或 VRChat 元件因參照位於虛擬形象之外而無法轉換時，取代按鈕會停用。

四個元件都顯示 **參照** 區段，內含元件欄位（標示為 **Phys Bone**、**Phys Bone Collider**、**Contact Sender** 或 **Contact Receiver**）與 **根 Transform**（物件參照）。元件欄位為必填，未指派任何東西時會顯示「找不到必要的元件。」。當被參照的元件位於同一個 GameObject 且該處只有一個適合的元件時，元件列會自動隱藏；當包裝元件的元件欄位為空時，會從同一個 GameObject 自動填入。

編輯場景物件時，變更元件或參照會立即更新被參照 VRChat 元件的 `rootTransform`（作為可復原的變更）。清除參照會清空目標的 `rootTransform`。Phys Bone 變體另外有 **忽略 Transform** 與 **碰撞體** 清單，各自在清單標題中附有開關。開關開啟時，清單會以解析後的參照取代 `VRCPhysBone` 的 `ignoreTransforms` 或 `colliders`；當開關開啟而清單為空時，對應的既有項目會被清除。

建置時，**Root Transform Path** 流程會在動態元件轉換流程之後的 **Generating** 階段執行。針對虛擬形象下的每個路徑包裝元件，它會尋找指派的元件（或同一個 GameObject 上該目標類型的元件），並對 Avatar Pose System 設定退回尋找名為 `APS_PB` 的子物件。它會在虛擬形象根下解析包裝元件的路徑參照，若找到的 Transform 與元件的 `rootTransform` 不同，就寫入該 Transform。發生以下情況時會回報錯誤：

- 找不到目標元件——**Root Transform Not Found**（找不到 `{0}` 元件；請檢查元件路徑）；
- 包裝元件具有無效的參照路徑——**Invalid Reference Path**（包裝元件在建置中略過；請檢查根 Transform 路徑）；
- 路徑在虛擬形象根下找不到物件——**Reference Path Not Found**（在路徑「`{0}`」找不到任何東西；請檢查根 Transform 路徑）。

### MAEX Phys Bone Root Transform Path

![MAEX Phys Bone Root Transform Path 檢視器](/modular-avatar-extensions/phys-bone-root-transform-path.png)

目標為 `VRCPhysBone`。除了 **根 Transform**，它還具有上述的 **忽略 Transform** 與 **碰撞體** 物件參照清單，各自受自己的開關控制，並套用到被參照 Phys Bone 的 `ignoreTransforms` 與 `colliders`。

### MAEX Phys Bone Collider Root Transform Path

![MAEX Phys Bone Collider Root Transform Path 檢視器](/modular-avatar-extensions/phys-bone-collider-root-transform-path.png)

目標為 `VRCPhysBoneCollider`，只包含共用的 **參照** 區段：元件欄位與 **根 Transform**。

### MAEX Contact Sender Root Transform Path

![MAEX Contact Sender Root Transform Path 檢視器](/modular-avatar-extensions/contact-sender-root-transform-path.png)

目標為 `VRCContactSender`，只包含共用的 **參照** 區段。

### MAEX Contact Receiver Root Transform Path

![MAEX Contact Receiver Root Transform Path 檢視器](/modular-avatar-extensions/contact-receiver-root-transform-path.png)

目標為 `VRCContactReceiver`，只包含共用的 **參照** 區段。

## MAEX Contact Sender

![MAEX Contact Sender 檢視器](/modular-avatar-extensions/contact-sender.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender** 新增。此元件會建置成 `VRCContactSender`。檢視器有 **形狀**、**篩選** 與 **Gizmos** 區段，形狀與篩選附有 **?** 說明按鈕，會開啟 VRChat Contacts 說明文件。

### 形狀

| 欄位 | 可見性與意義 |
| --- | --- |
| **形狀類型** | **Sphere**（預設）、**Capsule** 或 **Box**。 |
| **半徑** | 除非形狀為 **Box**，否則顯示；預設 `0.5`。 |
| **高度** | 僅在 **Capsule** 時顯示；預設 `2`。 |
| **大小** | 僅在 **Box** 時顯示；預設 `(1, 1, 1)`。 |
| **位置** | 局部位置偏移（預設 `0`）。 |
| **旋轉** | 局部旋轉偏移，以歐拉角編輯（預設為單位旋轉）。 |

### 篩選

- **內容類型**：接觸互動的對象（預設 `Everything`）。
- **僅限本機**：接觸是否僅限本機（預設關閉）。
- **碰撞標籤**：可重新排序的字串清單。每一列都有標籤選擇器，列出 VRChat 建議的標籤，並附有可輸入標籤的自由文字欄位；不符合任何建議的標籤會顯示 **Custom**。預設清單為空。

Contact Sender 沒有 **允許自身** 或 **允許他人** 欄位；那些是接收器的權限。

### Gizmos

**顯示 Gizmos** 切換 Scene 檢視中的繪製（預設開啟）。**Gizmo 色彩** 預設為黃色，也就是 VRChat 發送器的顏色。形狀會繪製在根 Transform 的空間中。

### 轉換為 VRCContactSender

建置時，流程會新增 `VRCContactSender`，複製相符欄位，解析 **根 Transform**（退回包裝元件的 Transform），然後移除包裝元件。如果 GameObject 已經有任何接觸元件（`ContactBase`），包裝元件會以非致命訊息略過並移除。

## MAEX Contact Receiver

![MAEX Contact Receiver 檢視器](/modular-avatar-extensions/contact-receiver.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver** 新增。此元件會建置成 `VRCContactReceiver`。其檢視器有 **形狀**、**篩選**、**接收器** 與 **Gizmos** 區段，在這些區段以及 **進階參數** 與 **寫入材質** 上都有 **?** 說明按鈕，皆會開啟 VRChat Contacts 說明文件。

### 形狀

形狀欄位的行為與發送器相同：**形狀類型**（**Sphere**、**Capsule** 或 **Box**）、**半徑**（除非為 Box 否則顯示）、**高度**（僅 Capsule）、**大小**（僅 Box）、**位置** 與 **旋轉**。

### 篩選

- **內容類型**：接觸接受的對象（預設 `Everything`）。
- **允許自身** 與 **允許他人**：只在 **內容類型** 包含 **Avatar** 時顯示；兩者預設皆開啟。
- **僅限本機**：預設關閉。
- **碰撞標籤**：可重新排序的清單，具有與發送器相同的建議標籤選擇器與自由文字欄位。空白的接收器會顯示警告說明方塊：「沒有碰撞標籤的接收器不會有任何作用。」

### 接收器

**接收器類型** 可選 **Constant**（預設）、**OnEnter** 或 **Proximity**。**參數** 指定由接觸驅動的參數。參數下方的資訊說明方塊會隨選取的類型改變：

- **Constant**：當有發送器位於接收器內時參數為 `1`，否則為 `0`。
- **OnEnter**：當合成速度高於 **最小速度** 時，參數為 `1` 一個影格；否則為 `0`。
- **Proximity**：參數依據發送器與接收器中心的接近程度介於 `0` 與 `1` 之間，偵測到多個發送器時使用最接近的一者。

**最小速度** 僅在 **OnEnter** 時顯示，預設為 `0.05`。**使用臉部接近度** 僅在 **Box** 時顯示，預設關閉；為盒狀啟用時，接近度提示改為描述與接收器 **+Z** 面的接近程度，而不是中心。**進階參數** 會展開 VRChat 進階參數設定。

### 寫入材質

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

### Gizmos

**顯示 Gizmos** 切換繪製（預設開啟）。**Gizmo 色彩** 預設為藍色，也就是 VRChat 接收器的顏色。

### 轉換為 VRCContactReceiver

建置時，流程會新增 `VRCContactReceiver`，複製相符欄位（包括接收器類型、參數、進階參數與材質寫入設定），解析 **根 Transform**（退回包裝元件的 Transform），然後移除包裝元件。如果 GameObject 已經有任何接觸元件（`ContactBase`），包裝元件會以非致命訊息略過並移除。

## 轉換既有的 VRChat 動態元件

你可以把既有的 VRChat 動態元件轉換成包裝元件，不必等到建置。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 與 `VRCContactReceiver` 上的元件內容選單提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 與 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批次項目會轉換選取範圍下的每個相符元件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 與 **Convert Contact Receivers To MAEX**。

轉換會依名稱複製 VRChat 元件的值，把 Transform 參照轉換成物件參照，並以包裝元件取代 VRChat 元件。GameObject 上對應的 Root Transform Path 包裝元件（若有）會被移除，因為包裝元件直接持有參照。當沒有可轉換的內容、物件已經有包裝元件，或物件不在虛擬形象下時，轉換會被拒絕並回報；虛擬形象外的 Transform、忽略 Transform 或碰撞體參照也會拒絕轉換，以免遺失。同一個 GameObject 已經有相符的 MAEX 包裝元件時，會以錯誤拒絕轉換。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [約束](./Constraints.md)
