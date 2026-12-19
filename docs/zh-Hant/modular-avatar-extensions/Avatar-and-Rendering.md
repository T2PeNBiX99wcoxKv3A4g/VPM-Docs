# 虛擬形象與渲染

Modular Avatar Extensions 在 **Add Component** 下的 **Modular Avatar EX** 選單中提供虛擬形象與渲染輔助元件。它們是建置階段輔助工具：把元件加到虛擬形象物件、在檢視器中設定，效果會在虛擬形象透過 Modular Avatar 的 NDMF 管線建置時套用。

| 元件 | 選單項目 | 可用性 |
| --- | --- | --- |
| Head Chop | **Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** | VRChat SDK 基礎套件（`com.vrchat.base`） |
| Change Material In Build | **Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** | 一律可用 |
| GPU Instancing | **Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** | VRChat Avatars SDK（`com.vrchat.avatars`）用於建置流程 |
| d4rk Avatar Optimizer Exclude | **Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** | 已安裝 d4rk Avatar Optimizer（`d4rkpl4y3r.d4rkavataroptimizer`） |

四個元件都衍生自 `AvatarMaexComponent`，並標記為 `INDMFEditorOnly`，每個元件也都有 `[DisallowMultipleComponent]` 標記。套件最後的建置步驟會從建置後的虛擬形象移除這些元件，除非元件以 `DontDestroyOnBuild` 選擇退出（這四個當中只有 d4rk Avatar Optimizer Exclude 會如此）。檢視器使用套件的 UI Toolkit 版面，並跟隨套件語言選擇器選取的語言。

## MAEX Head Chop

![MAEX Head Chop 檢視器](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** 會新增一個包裝元件，用來替代 VRChat 的 `VRCHeadChop`。它的設定與 VRChat 元件相同，差別在於每個目標骨骼都存成 Modular Avatar 的 `AvatarObjectReference`，而不是直接的 `Transform` 參照。這樣一來，在編輯或合併虛擬形象時，目標會持續跟隨它指向的物件，並在虛擬形象建置時解析成真正的 `Transform`。

此元件在安裝 VRChat SDK 基礎套件（`MAEX_VRCSDK3_BASE`）時可用。

### 檢視器

- **目標骨骼**：可重新排序的清單，附有新增與移除按鈕並可選取多列。每個項目描述一根要縮放的骨骼：
  - **Transform**：指向要縮放骨骼的 `AvatarObjectReference`。虛擬形象建置時，此參照會相對於包裝元件解析。
  - **縮放係數**：0 到 1 的滑桿搭配數字欄位。`0` 表示骨骼完全縮放消失；`1` 保留其一般縮放。
  - **套用條件**：選擇何時縮放該項目的快顯選單。選項有 **Always Apply**、**VR Only** 與 **Non-VR Only**（即 `VRCHeadChop.HeadChopBone.ApplyCondition` 的值）。
- **全域縮放係數**：0 到 1 的滑桿搭配數字欄位。它會套用到每根目標骨骼：`0` 會讓所有目標骨骼縮放消失，`1` 則讓每根骨骼自己的係數決定。預設為 `1`。

檢視器也會顯示資訊方塊：

> 建置虛擬形象時會轉換成 VRC Head Chop 元件。這些 Transform 是參照，因此會跟隨它們指向的物件，而此元件上的動畫也會移到轉換後的元件。

沒有任何縮放的編輯器預覽；效果由建置後虛擬形象中轉換後的 `VRCHeadChop` 套用。

### 建置轉換

`HeadChopConvertPass` 會把虛擬形象中的每個包裝元件轉換成 `VRCHeadChop`：

- 此流程在 Modular Avatar 外掛之後的 NDMF **Transforming** 階段執行，對象為 VRChat Avatar 3.0 平台。在 Modular Avatar 之後執行，讓指向 Modular Avatar 移動或合併過之物件的參照能解析到最終進入建置的物件。
- 它會找出虛擬形象階層中的所有 `ModularAvatarExtensionsHeadChop` 元件，包括未啟用的物件。
- 針對每個包裝元件，它會在相同的 GameObject 上新增 `VRCHeadChop` 並複製：
  - **目標骨骼** 到相同的清單位置，順序不變。每個項目的參照會透過包裝元件解析成 `Transform`；其 **縮放係數** 與 **套用條件** 會被複製。缺少的項目使用縮放係數 `0` 與 **Always Apply**。
  - **全域縮放係數** 與元件的啟用狀態。
- 接著包裝元件會被銷毀，因此建置後的虛擬形象中只留下 `VRCHeadChop`。
- 參照無法解析的項目會留在相同索引位置成為空項目，讓依索引指向目標骨骼的動畫曲線仍指向它們原本製作動畫的骨骼。有任何目標缺少時，建置會回報資訊訊息：**A head chop target is missing**，詳細內容為「`<object name>`：N 個目標沒有物件，因此它們被留空。」
- 轉換期間的例外會以包裝元件作為內容物件回報並重新擲出。

### 動畫重新指向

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

### 轉換既有的 VRC Head Chop

你也可以反過來，把既有的 `VRCHeadChop` 元件轉換成以參照為基礎的包裝元件：

- `VRCHeadChop` 元件標題上的內容選單中的 **Convert To MAEX Head Chop** 會轉換該單一元件。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** 會轉換選取物件下的每個有效 `VRCHeadChop`。它會非同步處理元件，在每個元件之間讓出控制以保持編輯器回應，並把工作合併成一個復原群組。成功時會在 Console 記錄 `[Modular Avatar EX] Converted N head chops to MAEX head chops.`。如果有任何元件被略過，對話框會列出數量與前十個問題，且每個問題都會記錄為 Console 警告。如果找不到有效元件，會顯示對話框說明選取範圍下沒有可轉換的 VRC Head Chop 元件。

轉換會在相同的 GameObject 上新增 `ModularAvatarExtensionsHeadChop`，把每個 Transform 替換成指向該物件的 `AvatarObjectReference`，複製縮放係數、套用條件、**全域縮放係數** 與啟用狀態，然後銷毀舊的 `VRCHeadChop`。這些變更會以單一合併的 `Undo` 群組記錄，因此一次復原即可還原先前的元件。

只有同時滿足以下所有條件時，`VRCHeadChop` 才會被轉換：

- 它位於虛擬形象下（否則訊息為 `'<name>' is not under an avatar.`）。
- 它的 GameObject 還沒有 `ModularAvatarExtensionsHeadChop`（否則為 `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- 每個非空的目標 Transform 都是虛擬形象根或其子物件。虛擬形象外的目標會停止轉換並顯示 `'<name>': The target transform <transform name> is outside the avatar.`。空的目標項目會留在相同索引位置成為空項目。

未傳入任何元件時會回報「沒有可轉換的內容。」

## MAEX Change Material In Build

![MAEX Change Material In Build 檢視器](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** 會在虛擬形象建置時替換 `Renderer` 上的材質。把元件放在你想變更材質的 `Renderer` 所在同一個 GameObject 上；元件會在自己所在的物件上尋找 `Renderer`。

檢視器顯示可重新排序的材質變更清單（`MaterialChangeData` 項目），底部有新增與移除按鈕。每個項目有兩列：

- **Slot 選擇器**：下拉選單，列出目標 `Renderer` 的材質槽，格式為 `Element 0: <material name>`（沒有材質的槽則為 `Element 0: Empty`）。收合時的欄位會把選取的槽顯示為 `Element 0`。選擇槽也會把旁邊的預覽欄位填入該槽目前的材質。底層資料儲存槽索引（`MaterialIndex`）。
- **設定材質為**：替換用 `Material` 資產的 Object 欄位（不允許場景物件）。這會存成項目的 `Material`。
- 兩者之間有一個唯讀 Object 欄位，會預覽目前指派給所選槽的材質。

如果同一個物件上找不到 `Renderer`，每個項目會顯示警告 **Renderer is not assigned or found in the target component.**。元件會保存一個快取的 `Renderer` 參照，並在元件被驗證時重新整理。在沒有自訂 UI 的預製體覆寫比較中，每個項目會退回其單純儲存的槽索引與材質欄位。

### 建置流程

`ChangeMaterialInBuildPass` 會在 MAEX 外掛的 **Generating** 階段套用變更（外掛程式在所有平台執行；此階段在 Modular Avatar 的 **Transforming** 階段之前）：

- 它會找出虛擬形象階層中的每個 `ModularAvatarExtensionsChangeMaterialInBuild`，包括未啟用的物件，並記錄找到的數量。
- 針對每個元件，它會以 `GetComponent<Renderer>()` 取得相同 GameObject 上的 `Renderer`。如果沒有，會回報非致命錯誤並略過該元件：
  - **Renderer Not Found**：「The change material in build component has no renderer on its object.」提示為「Put the component on the object that has the renderer you want to change.」
- 它會讀取渲染器的 `sharedMaterials` 一次，並依槽索引去除重複項目，只以 `MaterialIndex` 比較 `MaterialChangeData`。當清單中有多個項目指向同一個槽時，只使用該槽的第一個項目。
- 索引小於 `0` 或達到或超過材質槽數量的項目會回報為非致命錯誤。只會回報第一個無效項目，有效項目仍會被套用：
  - **Material Index Out Of Range**：「Material index {0} is out of range: the renderer has {1} material slots.」，其中 `{0}` 填入索引，`{1}` 填入槽數量。提示為「Pick a slot the renderer has, or add the material to it first.」
- 每個有效項目會把替換材質寫入共用材質陣列中該項目的索引位置。沒有替換材質的項目會把該槽清成沒有材質。更新後的陣列會寫回 `renderer.sharedMaterials`，因此建置後虛擬形象的渲染器會使用替換材質；專案中的來源資產與建置外的場景渲染器不會被修改。

## MAEX GPU Instancing

![MAEX GPU Instancing 檢視器](/modular-avatar-extensions/gpu-instancing.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** 會在建置虛擬形象時，為虛擬形象使用的材質開啟 GPU instancing。此元件沒有設定。虛擬形象中任何位置的單一元件都會套用到整個虛擬形象，包括放在未啟用物件上的元件；不需要放在渲染器或任何特定物件上。

檢視器顯示 **行為** 區段與資訊方塊：

> 建置虛擬形象時，它使用的每個材質都會被替換成已開啟 GPU instancing 的副本。動畫切換到的材質也涵蓋在內，已經開啟 instancing 的材質則保持原樣。

下方有一則提示：

> 虛擬形象中任何位置的單一元件都會套用到整個虛擬形象。

### 建置流程

建置工作由 `GpuInstancingPass` 實作，只有在安裝 VRChat Avatars SDK 時才會編譯（`MAEX_VRCSDK3_AVATARS`），在 VRChat Avatar 3.0 平台上執行，並使用建置的動畫服務（`AnimatorServicesContext`）：

- 如果虛擬形象階層中任何位置都沒有 `ModularAvatarExtensionsGpuInstancing` 元件（包括未啟用物件），流程會直接返回而不做任何變更。
- 否則它會巡訪虛擬形象下的每個 `Renderer`，包括未啟用的渲染器，並查看 `renderer.sharedMaterials` 中的每個項目。材質會透過以來源材質為鍵的快取解析，因此被多個槽、渲染器或剪輯使用的材質會對應到單一副本：
  - `null` 槽保持 `null`。
  - 已經將 `enableInstancing` 設為 `true` 的材質會原樣使用；不會被複製或修改。
  - 任何其他材質會以 `new Material(material) { enableInstancing = true }` 複製。副本會向建置資產儲存器註冊，並在渲染器上取代原始材質。
- 由於材質是與其他所有使用者共用的專案資產，原始材質保持不變；只有副本會被建置後的虛擬形象使用。
- 動畫剪輯也涵蓋在內。流程會從建置的動畫索引中解析物件參照曲線所參照的每個 `Material`，包括只出現在剪輯中而不在任何渲染器上的材質，然後改寫這些曲線，使動畫中的材質切換指向副本而不是原始材質。

## MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude 檢視器](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** 會標記所在的物件，讓 d4rk Avatar Optimizer 不要最佳化它。只有當專案中安裝 d4rk Avatar Optimizer 套件（`d4rkpl4y3r.d4rkavataroptimizer`，定義 `MAEX_D4RK_AVATAR_OPTIMIZER`）時，元件、其檢視器與修補程式才會被編譯。元件沒有設定。

其檢視器只顯示一個資訊方塊：

> 此物件會從 d4rk Avatar Optimizer 中排除。

### 排除的運作方式

- 套件透過 Harmony 修補載入器 `Loader`（限定名稱 `io.github.ykysnk.modular-avatar-extensions.patches`，顯示名稱 **Modular Avatar Extensions Patches**）註冊 Harmony 修補 `D4RkAvatarOptimizerPatches`。只有在定義 `MAEX_D4RK_AVATAR_OPTIMIZER` 時才會載入此修補。
- 修補程式會前綴 `d4rkAvatarOptimizer.GetAllExcludedTransforms`。如果最佳化器快取的排除集合（其 `cache_GetAllExcludedTransforms` 欄位）已存在，修補程式會傳回該快取。否則它會透過反向修補呼叫原始方法，然後在最佳化器的 Transform 下尋找每個 `ModularAvatarExtensionsD4RkAvatarOptimizerExclude`（包括未啟用物件），並在傳回前把每個元件的 `Transform` 及其所有子孫加入排除集合。
- 因為標記物件的每個子孫也會被加入，把元件放在想保留的最高物件上，就會排除該物件及其下方的一切。
- 與本頁其他元件不同，`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` 覆寫 `DontDestroyOnBuild` 傳回 `true`，因此套件在建置最後的清理步驟不會移除它。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [圖示產生器](./Icons.md)
