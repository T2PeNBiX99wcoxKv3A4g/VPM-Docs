# MAEX Phys Bone Root Transform Path（已棄用）

![MAEX Phys Bone Root Transform Path 檢視器](/modular-avatar-extensions/phys-bone-root-transform-path.png)

目標為 `VRCPhysBone`。除了 **根 Transform**，它還具有上述的 **忽略 Transform** 與 **碰撞體** 物件參照清單，各自受自己的開關控制，並套用到被參照 Phys Bone 的 `ignoreTransforms` 與 `colliders`。

## 棄用與遷移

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

## 舊版參照與建置行為

四個元件都顯示 **參照** 區段，內含元件欄位（標示為 **Phys Bone**、**Phys Bone Collider**、**Contact Sender** 或 **Contact Receiver**）與 **根 Transform**（物件參照）。元件欄位為必填，未指派任何東西時會顯示「找不到必要的元件。」。當被參照的元件位於同一個 GameObject 且該處只有一個適合的元件時，元件列會自動隱藏；當包裝元件的元件欄位為空時，會從同一個 GameObject 自動填入。

編輯場景物件時，變更元件或參照會立即更新被參照 VRChat 元件的 `rootTransform`（作為可復原的變更）。清除參照會清空目標的 `rootTransform`。Phys Bone 變體另外有 **忽略 Transform** 與 **碰撞體** 清單，各自在清單標題中附有開關。開關開啟時，清單會以解析後的參照取代 `VRCPhysBone` 的 `ignoreTransforms` 或 `colliders`；當開關開啟而清單為空時，對應的既有項目會被清除。

建置時，**Root Transform Path** 流程會在動態元件轉換流程之後的 **Generating** 階段執行。針對虛擬形象下的每個路徑包裝元件，它會尋找指派的元件（或同一個 GameObject 上該目標類型的元件），並對 Avatar Pose System 設定退回尋找名為 `APS_PB` 的子物件。它會在虛擬形象根下解析包裝元件的路徑參照，若找到的 Transform 與元件的 `rootTransform` 不同，就寫入該 Transform。發生以下情況時會回報錯誤：

- 找不到目標元件——**Root Transform Not Found**（找不到 `{0}` 元件；請檢查元件路徑）；
- 包裝元件具有無效的參照路徑——**Invalid Reference Path**（包裝元件在建置中略過；請檢查根 Transform 路徑）；
- 路徑在虛擬形象根下找不到物件——**Reference Path Not Found**（在路徑「`{0}`」找不到任何東西；請檢查根 Transform 路徑）。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [MAEX Phys Bone](./Phys-Bone.md)
