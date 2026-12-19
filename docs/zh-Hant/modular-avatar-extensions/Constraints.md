# 約束

**Modular Avatar EX &gt; Constraint** 元件包裝了六種 Transform 約束，讓你在組裝虛擬形象時可以編輯並預覽：

- **MAEX Parent Constraint**（`ModularAvatarExtensionsParentConstraint`）
- **MAEX Position Constraint**（`ModularAvatarExtensionsPositionConstraint`）
- **MAEX Rotation Constraint**（`ModularAvatarExtensionsRotationConstraint`）
- **MAEX Scale Constraint**（`ModularAvatarExtensionsScaleConstraint`）
- **MAEX Aim Constraint**（`ModularAvatarExtensionsAimConstraint`）
- **MAEX Look At Constraint**（`ModularAvatarExtensionsLookAtConstraint`）

每個包裝元件都會在編輯器中自行求解，因此受約束的物件不必進入播放模式，就能在你編輯時移動、旋轉或縮放。建置虛擬形象時，包裝元件會被替換成對應的 VRChat 約束
（`VRCParentConstraint`、`VRCPositionConstraint`、`VRCRotationConstraint`、`VRCScaleConstraint`、`VRCAimConstraint` 或
`VRCLookAtConstraint`）。如果未安裝 VRChat SDK，則改為轉換成對應的 Unity 約束
（`ParentConstraint`、`PositionConstraint`、`RotationConstraint`、`ScaleConstraint`、`AimConstraint` 或
`LookAtConstraint`）。

從 **Add Component &gt; Modular Avatar EX &gt; Constraint &gt; MAEX Parent Constraint** 新增元件（其他類型也一樣）。

## 共用檢視器

六個包裝元件共用相同的檢視器版面，約束特有的列位於 **約束設定** 內。

最上方：

- **啟動** 會重新計算偏移，讓受約束的物件保持目前的 Transform。
- **歸零** 會把偏移重設為讓來源維持不變的值（位置與旋轉為零，縮放為一）。
- **是否啟用** 會開啟或關閉約束求解與轉換。
- **權重** 是約束的整體影響力，以 0 到 1 的滑桿顯示。開啟 **自由編輯** 會把滑桿換成可接受任意值的純數字欄位，預覽會以該值混合，而不加以箝制。

**鎖定** 位於 **約束設定** 最上方。它會讓偏移保持原樣，使約束即使在物件被移動時仍持續驅動物件。關閉時，偏移會跟隨編輯模式中的物件：如果有東西移動了受約束的物件，就會重新烘焙偏移以保留該次移動。開啟 **鎖定** 時，可鎖定的偏移與靜止欄位會被停用；軸向開關與小數位數仍可編輯。

最上方的列下方是這些區段：

| 區段 | 內容 |
| --- | --- |
| **約束設定** | **鎖定** 與該約束類型的欄位（靜止值、偏移、受影響軸、小數位數，以及 Aim、Look At 的旋轉軸與向上設定）。 |
| **來源** | 受約束值的取用來源清單。清單可以重新排序，列可以從頁尾新增與移除，並可選取多列。 |
| **進階設定** | **目標 Transform**、**平滑係數**、**在局部空間求解**、**凍結至世界空間** 與 **解除凍結時重新烘焙偏移**。 |
| **建置** | **僅限編輯器**，啟用時會顯示警告方塊。 |

每個 **來源** 列包含：

- **來源**：虛擬形象物件參照。在其他建置步驟移動階層之後，它會再次解析，因此會跟隨 Modular Avatar 最終得到的物件。
- **權重**：該來源的貢獻程度，使用相同的 0 到 1 滑桿與其專屬的 **自由編輯** 開關，以支援不箝制的值。
- **位置偏移** 與 **旋轉偏移**：僅顯示於 Parent Constraint，每個來源各自帶有自己的偏移。

沒有目標的來源在建置時會略過並發出警告（「A constraint source is missing」）。在編輯器預覽中，空值、沒有解析出目標，或權重為零或更低的來源會被忽略。

### 進階設定

這些選項對應 VRChat 約束功能，只在包裝元件轉換成 VRChat 約束時複製；轉換成 Unity 約束時只會帶入權重、啟用狀態、鎖定狀態與來源。

- **目標 Transform**：約束驅動的物件。留空則驅動元件所在的物件。
- **平滑係數**：約束抵達目標所需的時間，而不是直接跳至目標。不受 1 限制。預覽會顯示最終穩定下來的姿勢，而不是過渡期間的畫面。
- **在局部空間求解**：使用來源的局部位置、旋轉與縮放來求解，並寫入目標的局部 Transform，而不是在世界空間中運作。
- **凍結至世界空間**：忽略來源並保持世界姿勢，直到關閉為止。預覽也會以相同方式保持姿勢。
- **解除凍結時重新烘焙偏移**：關閉 **凍結至世界空間** 時，先烘焙偏移，讓物件留在凍結時的位置，而不是跳回去。

### 建置行為與僅限編輯器

轉換會在 Modular Avatar 之後的 NDMF 建置階段執行，因此對 Modular Avatar 移動或合併之物件的參照，會解析到最終的物件。內建約束有對應的每個欄位都會被複製，然後移除包裝元件。為包裝元件製作動畫的動畫曲線會重新指向轉換後的約束：權重、靜止／偏移值、軸向開關、滾轉與類似欄位上的曲線會重新命名為 Unity 約束屬性名稱（若安裝了 VRChat SDK，則為 VRChat 約束的對應名稱），包括來源權重與各來源的 Parent Constraint 偏移。僅限 VRChat 的欄位會重新命名為其 VRChat 約束屬性；僅限編輯器的旗標或預覽輔助欄位上的曲線沒有對應欄位，會留在原處而不起作用。在 VRChat 上，只有最前面的幾個來源項目可以製作動畫，超過該上限的曲線不會被重新指向。

啟用 **僅限編輯器** 時，不會從包裝元件建置任何內容：元件會在建置期間被移除，物件則保留編輯器預覽給它的 Transform。檢視器會顯示警告 *「僅限編輯器：不會從此約束建置任何內容，建置虛擬形象時會移除此元件。物件會保留預覽給它的 Transform。」*

每個約束檢視器底部的資訊方塊寫著 *「建置虛擬形象時會轉換：轉換成 VRChat 約束，或未安裝 VRChat SDK 時轉換成 Unity 約束。」*

## MAEX Parent Constraint

![MAEX Parent Constraint 檢視器](/modular-avatar-extensions/parent-constraint.png)

Parent Constraint 會跟隨其來源的位置與旋轉。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止位置** | 約束不影響的軸上使用的位置。 |
| **靜止旋轉** | 約束不影響的軸上使用的旋轉。 |
| **凍結位置軸** | 約束寫入位置的軸。 |
| **凍結旋轉軸** | 約束寫入旋轉的軸。 |
| **位置小數位數** | 寫入位置時保留的小數位數，0 到 6（預設 4）。 |
| **旋轉小數位數** | 寫入旋轉時保留的小數位數，0 到 6（預設 4）。 |

與 Position 和 Rotation Constraint 不同，Parent Constraint 沒有單一偏移欄位：每個來源各自帶有 **位置偏移** 與 **旋轉偏移**。在預覽中，來源會把物件放在其位置加上「其旋轉套用至位置偏移」的位置（偏移不會被來源縮放），並將其旋轉乘上旋轉偏移。位置是這些點的加權平均，再依權重從 **靜止位置** 混合。旋轉是各來源的加權正規化 lerp 平均，在物件的父空間中與 **靜止旋轉** 混合，並依受影響軸篩選。**啟動** 會把位置與旋轉差異分配到每個來源的偏移，使平均落在物件上；**歸零** 會清除每個來源的位置與旋轉偏移。

建置時，VRChat parent constraint 會保留各來源的偏移（`ParentPositionOffset` 與 `ParentRotationOffset`），Unity 的 `ParentConstraint` 則會將它們接收為位移與旋轉偏移陣列。

## MAEX Position Constraint

![MAEX Position Constraint 檢視器](/modular-avatar-extensions/position-constraint.png)

Position Constraint 會跟隨其來源的位置。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止位置** | 約束不影響的軸上使用的位置。 |
| **位置偏移** | 加到來源平均位置上的偏移。 |
| **凍結位置軸** | 約束寫入的軸。 |
| **位置小數位數** | 寫入時保留的小數位數，0 到 6（預設 4）。 |

預覽會取來源位置的加權平均，加上 **位置偏移**，再依權重從 **靜止位置** 混合，且只寫入啟用的軸。來源是在約束求解所在的空間中讀取：通常是世界空間，開啟 **在局部空間求解** 時則為其局部 Transform。**啟動** 會依目前目標位置與來源平均值烘焙偏移；**歸零** 會把偏移重設為零。

建置時會變成 `VRCPositionConstraint` 或 Unity 的 `PositionConstraint`，帶有靜止位置、偏移與受影響軸。

## MAEX Rotation Constraint

![MAEX Rotation Constraint 檢視器](/modular-avatar-extensions/rotation-constraint.png)

Rotation Constraint 會跟隨其來源的旋轉。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止旋轉** | 約束不影響的軸上使用的旋轉。 |
| **旋轉偏移** | 加到取自來源之旋轉上的歐拉偏移。 |
| **凍結旋轉軸** | 約束寫入的軸。 |
| **旋轉小數位數** | 寫入時保留的小數位數，0 到 6（預設 4）。 |

預覽會以加權正規化 lerp 平均混合來源旋轉（與 Unity 及 VRChat 混合四元數來源的方式相同），乘上歐拉 **旋轉偏移**，並在物件的父空間中與 **靜止旋轉** 混合，同時依受影響軸與權重篩選。遮罩套用於物件的局部旋轉，因此約束未指定的軸會保持原狀。**啟動** 會依目前旋轉與來源平均值烘焙偏移；**歸零** 會把偏移重設為零。

建置時會變成 `VRCRotationConstraint` 或 Unity 的 `RotationConstraint`，帶有靜止旋轉、偏移與受影響軸。

## MAEX Scale Constraint

![MAEX Scale Constraint 檢視器](/modular-avatar-extensions/scale-constraint.png)

Scale Constraint 會跟隨其來源的縮放。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止縮放** | 約束不影響的軸上使用的縮放；預設為 (1, 1, 1)。 |
| **縮放偏移** | 乘到取自來源之縮放上的縮放倍率；預設為 (1, 1, 1)。 |
| **凍結縮放軸** | 約束寫入的軸。 |
| **縮放小數位數** | 寫入時保留的小數位數，0 到 6（預設 4）。 |

由於 VRChat scale constraint 會乘上其來源縮放，預覽會以加權幾何平均混合來源縮放，使編輯器結果與建置後的虛擬形象一致。若來源有零或負的縮放分量，就沒有對數值，因此預覽在這種情況下會退回單純的加權平均。結果會乘以 **縮放偏移**（`Vector3.Scale`），再依權重從 **靜止縮放** 混合，且只寫入啟用的軸。**啟動** 會把偏移設為目前目標縮放除以來源平均值；**歸零** 會把偏移重設為 (1, 1, 1)。

建置時會變成 `VRCScaleConstraint` 或 Unity 的 `ScaleConstraint`，帶有靜止縮放、偏移與受影響軸。

## MAEX Aim Constraint

![MAEX Aim Constraint 檢視器](/modular-avatar-extensions/aim-constraint.png)

Aim Constraint 會讓物件的某個局部軸指向其來源。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止旋轉** | 約束不影響的軸上使用的旋轉。 |
| **旋轉偏移** | 加到取自來源之旋轉上的歐拉偏移。 |
| **瞄準軸** | 指向來源的局部軸；預設為 (0, 0, 1)。 |
| **向上軸** | 保持朝上的局部軸；預設為 (0, 1, 0)。 |
| **世界向上** | 向上方向的來源：`SceneUp`、`ObjectUp`、`ObjectRotationUp`、`Vector` 或 `None`。預設為 `SceneUp`。 |
| **世界向上向量** | `Vector` 模式使用的向上方向；預設為 (0, 1, 0)。 |
| **世界向上 Transform** | `ObjectUp` 與 `ObjectRotationUp` 模式中取得向上方向的物件。 |
| **凍結旋轉軸** | 約束寫入的軸。 |
| **旋轉小數位數** | 寫入時保留的小數位數，0 到 6（預設 4）。 |

預覽會將 **瞄準軸** 指向來源的加權平均位置。向上方向取決於 **世界向上**：`SceneUp` 使用世界向上；`ObjectUp` 使用從目標朝向 **世界向上 Transform** 的方向（沒有可用的物件時退回 **向上軸**）；`ObjectRotationUp` 使用套用到 **向上軸** 的 **世界向上 Transform** 旋轉（在局部空間求解時為其局部旋轉）；`Vector` 使用正規化後的 **世界向上向量**；`None` 使用正規化後的 **向上軸**（若為零則退回世界向上）。接著會把 look rotation 從正向調整到設定的 **瞄準軸**。加上歐拉 **旋轉偏移**，結果在受影響軸上與 **靜止旋轉** 混合。如果沒有可用的來源，或朝向它們的方向為零，就不更動旋轉。

**啟動** 會設定 **旋轉偏移**，讓物件保持目前的旋轉；**歸零** 會把 **旋轉偏移** 重設為零。建置時會變成 `VRCAimConstraint` 或 Unity 的 `AimConstraint`，帶有瞄準軸與向上軸、世界向上模式、世界向上向量、世界向上 Transform、受影響軸、靜止旋轉與偏移。

## MAEX Look At Constraint

![MAEX Look At Constraint 檢視器](/modular-avatar-extensions/look-at-constraint.png)

Look At Constraint 會讓物件轉向面對其來源。其 **約束設定** 包含：

| 欄位 | 意義 |
| --- | --- |
| **鎖定** | 保持目前的偏移，讓求解優先於移動。 |
| **靜止旋轉** | 約束不影響的軸上使用的旋轉。 |
| **旋轉偏移** | 加到取自來源之旋轉上的歐拉偏移。 |
| **滾轉** | 繞著注視方向的滾轉角度（度），從 -180 到 180。 |
| **使用向上 Transform** | 保持物件的向上方向指向 **世界向上 Transform**。 |
| **世界向上 Transform** | 開啟 **使用向上 Transform** 時作為向上目標的物件。 |
| **旋轉小數位數** | 寫入時保留的小數位數，0 到 6（預設 4）。 |

預覽會從目標的位置看向來源的加權平均位置。向上方向為世界向上，或在 **使用向上 Transform** 開啟時為從目標朝向 **世界向上 Transform** 的方向。**滾轉** 會以 Unity 與 VRChat 的正負號慣例（繞負 Z 旋轉）套用到注視方向，接著加上 **旋轉偏移**，結果再依權重與 **靜止旋轉** 混合。所有旋轉軸都會被寫入；此約束沒有軸向遮罩。如果沒有可用的來源，或朝向它們的方向為零，就不更動旋轉。

**啟動** 會設定 **旋轉偏移**，讓物件保持目前的旋轉；**歸零** 會把 **旋轉偏移** 與 **滾轉** 都重設為零。建置時會變成 `VRCLookAtConstraint` 或 Unity 的 `LookAtConstraint`，帶有靜止旋轉、偏移、滾轉、向上 Transform 開關與世界向上 Transform。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [反應式物件](./Reactive-Objects.md)：Constraint Disabler，在編輯時關閉 VRChat／Unity 約束或 MAEX 約束包裝元件，並在建置期間重新開啟，讓轉換後的約束處於啟用狀態。
