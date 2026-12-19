# MAEX Head Chop

![MAEX Head Chop 檢視器](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** 會新增一個包裝元件，用來替代 VRChat 的 `VRCHeadChop`。它的設定與 VRChat 元件相同，差別在於每個目標骨骼都存成 Modular Avatar 的 `AvatarObjectReference`，而不是直接的 `Transform` 參照。這樣一來，在編輯或合併虛擬形象時，目標會持續跟隨它指向的物件，並在虛擬形象建置時解析成真正的 `Transform`。

此元件在安裝 VRChat SDK 基礎套件（`MAEX_VRCSDK3_BASE`）時可用。

## 檢視器

- **目標骨骼**：可重新排序的清單，附有新增與移除按鈕並可選取多列。每個項目描述一根要縮放的骨骼：
  - **Transform**：指向要縮放骨骼的 `AvatarObjectReference`。虛擬形象建置時，此參照會相對於包裝元件解析。
  - **縮放係數**：0 到 1 的滑桿搭配數字欄位。`0` 表示骨骼完全縮放消失；`1` 保留其一般縮放。
  - **套用條件**：選擇何時縮放該項目的快顯選單。選項有 **Always Apply**、**VR Only** 與 **Non-VR Only**（即 `VRCHeadChop.HeadChopBone.ApplyCondition` 的值）。
- **全域縮放係數**：0 到 1 的滑桿搭配數字欄位。它會套用到每根目標骨骼：`0` 會讓所有目標骨骼縮放消失，`1` 則讓每根骨骼自己的係數決定。預設為 `1`。

檢視器也會顯示資訊方塊：

> 建置虛擬形象時會轉換成 VRC Head Chop 元件。這些 Transform 是參照，因此會跟隨它們指向的物件，而此元件上的動畫也會移到轉換後的元件。

沒有任何縮放的編輯器預覽；效果由建置後虛擬形象中轉換後的 `VRCHeadChop` 套用。

## 建置轉換

`HeadChopConvertPass` 會把虛擬形象中的每個包裝元件轉換成 `VRCHeadChop`：

- 此流程在 Modular Avatar 外掛之後的 NDMF **Transforming** 階段執行，對象為 VRChat Avatar 3.0 平台。在 Modular Avatar 之後執行，讓指向 Modular Avatar 移動或合併過之物件的參照能解析到最終進入建置的物件。
- 它會找出虛擬形象階層中的所有 `ModularAvatarExtensionsHeadChop` 元件，包括未啟用的物件。
- 針對每個包裝元件，它會在相同的 GameObject 上新增 `VRCHeadChop` 並複製：
  - **目標骨骼** 到相同的清單位置，順序不變。每個項目的參照會透過包裝元件解析成 `Transform`；其 **縮放係數** 與 **套用條件** 會被複製。缺少的項目使用縮放係數 `0` 與 **Always Apply**。
  - **全域縮放係數** 與元件的啟用狀態。
- 接著包裝元件會被銷毀，因此建置後的虛擬形象中只留下 `VRCHeadChop`。
- 參照無法解析的項目會留在相同索引位置成為空項目，讓依索引指向目標骨骼的動畫曲線仍指向它們原本製作動畫的骨骼。有任何目標缺少時，建置會回報資訊訊息：**A head chop target is missing**，詳細內容為「`<object name>`：N 個目標沒有物件，因此它們被留空。」
- 轉換期間的例外會以包裝元件作為內容物件回報並重新擲出。

## 動畫重新指向

由於包裝元件在建置時會被銷毀，綁定到 `ModularAvatarExtensionsHeadChop` 的動畫曲線原本會驅動一個已不存在的元件。此流程會透過建置的動畫服務收集每個包裝元件所在 GameObject 的所有動畫路徑（包括物件被移出前所在的路徑），然後重新指向這些路徑所使用的每個動畫剪輯：

| `ModularAvatarExtensionsHeadChop` 上的曲線 | 變成 `VRCHeadChop` 上的 |
| --- | --- |
| `m_Enabled` | `m_Enabled` |
| `globalScaleFactor` | `globalScaleFactor` |
| `targetBones.Array.size` | `targetBones.Array.size` |
| `targetBones.Array.data[i].scaleFactor` | `targetBones.Array.data[i].scaleFactor` |
| `targetBones.Array.data[i].applyCondition` | `targetBones.Array.data[i].applyCondition` |
| `targetBones.Array.data[i].transform` 或 `targetBones.Array.data[i].transform.targetObject` 上的物件參照曲線 | `targetBones.Array.data[i].transform` 上的物件參照曲線，關鍵影格值從 `GameObject`、`Transform` 或 `Component` 轉換成 `Transform` |

每個轉換後的曲線會寫入相同物件路徑上的 `VRCHeadChop` 綁定，並清除原本的包裝元件綁定。空值的物件參照關鍵影格保持空值。沒有對應屬性的曲線保持不變。重新指向需要建置的動畫服務；如果建置未提供動畫服務，包裝元件仍會被轉換，但曲線不會被重新指向。

## 轉換既有的 VRC Head Chop

你也可以反過來，把既有的 `VRCHeadChop` 元件轉換成以參照為基礎的包裝元件：

- `VRCHeadChop` 元件標題上的內容選單中的 **Convert To MAEX Head Chop** 會轉換該單一元件。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** 會轉換選取物件下的每個有效 `VRCHeadChop`。它會非同步處理元件，在每個元件之間讓出控制以保持編輯器回應，並把工作合併成一個復原群組。成功時會在 Console 記錄 `[Modular Avatar EX] Converted N head chops to MAEX head chops.`。如果有任何元件被略過，對話框會列出數量與前十個問題，且每個問題都會記錄為 Console 警告。如果找不到有效元件，會顯示對話框說明選取範圍下沒有可轉換的 VRC Head Chop 元件。

轉換會在相同的 GameObject 上新增 `ModularAvatarExtensionsHeadChop`，把每個 Transform 替換成指向該物件的 `AvatarObjectReference`，複製縮放係數、套用條件、**全域縮放係數** 與啟用狀態，然後銷毀舊的 `VRCHeadChop`。這些變更會以單一合併的 `Undo` 群組記錄，因此一次復原即可還原先前的元件。

只有同時滿足以下所有條件時，`VRCHeadChop` 才會被轉換：

- 它位於虛擬形象下（否則訊息為 `'<name>' is not under an avatar.`）。
- 它的 GameObject 還沒有 `ModularAvatarExtensionsHeadChop`（否則為 `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- 每個非空的目標 Transform 都是虛擬形象根或其子物件。虛擬形象外的目標會停止轉換並顯示 `'<name>': The target transform <transform name> is outside the avatar.`。空的目標項目會留在相同索引位置成為空項目。

未傳入任何元件時會回報「沒有可轉換的內容。」

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
