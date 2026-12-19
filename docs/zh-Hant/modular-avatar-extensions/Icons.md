# 圖示產生器

圖示產生器元件會為 Modular Avatar 選單算繪預覽圖示。你不必手動繪製或擷取圖示，只要讓產生器指向描述選單項目內容的 Modular Avatar 元件，套件就會把該物件（或物件集合）算繪成透明 PNG，並指派到選單項目的 **Icon** 欄位。

圖示會在你工作時於編輯器中產生並存成專案資產，因此在編輯器、預製體預覽與虛擬形象建置中都能使用：

- **MAEX Icon Generator** 會讀取同一個物件上的 Modular Avatar Menu Item、Object Toggle 與 Shape Changer。
- **MAEX Icon Generator Of Reference** 會算繪清單中參照的任何物件，並可選擇套用來自 **MAEX Extra Data - With Shape Key** 元件的形狀鍵值。
- **MAEX Icon Generator Target** 是小型輔助元件，會把已產生的圖示複製到另一個 Menu Item。

圖示算繪路徑基於 [One Click Inventory](https://github.com/weasel-club/OneClickInventory)（MIT）；其授權條款隨套件以 `LICENSE-One-Click-Inventory` 一併包含。

![MAEX Icon Generator 檢視器](/modular-avatar-extensions/icon-generator.png)

## 共用檢視器

三個圖示產生器檢視器共用相同的設定卡片。

| 欄位 | 說明 |
| --- | --- |
| **Icon** | 已產生 `Texture2D` 的唯讀預覽。 |
| **Preset** | 已產生圖示之 `TextureImporter` 的選用 `Preset`。只接受目標類型為 `TextureImporter` 的預設集。選取的預設集會依專案記在編輯器偏好設定中，並供每個產生器使用。 |
| **Width** | 縮放後產生圖示的寬度。預設 `256`。 |
| **Height** | 縮放後產生圖示的高度。預設 `256`。 |
| **Generate Icon** | 使用目前設定強制立即重新算繪。當此元件不是其 GameObject 上的作用中產生器時停用。 |
| **Add Reference Extra Data...** | 下拉選單，會把 `IExtraData` 元件加到這個 GameObject。此套件中唯一的項目是 **MAEX Extra Data - With Shape Key**。 |

產生圖示時，PNG 的 `TextureImporter` 會設為 **Alpha Is Transparency** 並使用來自輸入的 **Alpha Source**，然後套用選取的預設集（若有）並重新匯入匯入器。

產生的圖示會以共用 40 字元 SHA-1 雜湊名稱的兩個檔案儲存在 `Assets/ModularAvatarExtensionsIconGenerator/`：

```
Assets/ModularAvatarExtensionsIconGenerator/
  <hash>.png      Generated icon texture
  <hash>.asset    ModularAvatarExtensionsIcon (stores iconNameWithLastTime)
```

雜湊是從參照的物件、其網格、其 FBX 與材質的資產 GUID，以及形狀鍵路徑、名稱與值計算而來。由於雜湊不包含名稱，兩個算繪相同內容的產生器會共用一個圖示檔案。`.asset` 儲存同一組輸入的第二個雜湊，但包含資產檔案修改時間（`iconNameWithLastTime`），因此編輯 FBX 或材質會觸發重新算繪，而在場景中移動元件則不會。

選取 `ModularAvatarExtensionsIcon` 資產時，會顯示其儲存的 `iconNameWithLastTime` 雜湊與對應的 PNG 預覽。其檢視器說明文字為「This file stores the icon hash values.」

## 圖示產生流程

1. 把描述選單項目（或你想繪製的物件）的 Modular Avatar 元件放在虛擬形象上。將 **MAEX Icon Generator** 或 **MAEX Icon Generator Of Reference** 加到與 Modular Avatar Menu Item 相同的 GameObject。
2. 設定 **Width**、**Height**，如有需要再設定 **Preset**。
3. 套件會偵測變更並在背景算繪圖示：把參照的物件複製到暫存物件中、啟用它們、把形狀鍵值套用到 Skinned Mesh Renderer，並以暫存相機在圖層 21 上對透明背景算繪，然後裁掉透明邊框並把結果縮放到目標尺寸。
4. 新的 PNG 會寫入產生的圖示資料夾，並指派到 Menu Item 的 **PortableControl.Icon** 欄位（記錄為可復原的「Change Icon」動作），產生器的 **Icon** 欄位也會更新。
5. 建置虛擬形象時，NDMF 流程 `io.github.ykysnk.ModularAvatarExtensions.IconGenerator`（Generating 階段，顯示名稱「Modular Avatar Extensions Icon Generator」）會把每個產生器產生的貼圖寫入其 GameObject 上 `ModularAvatarMenuItem` 的圖示。

自動產生只會在編輯器的編輯模式中對場景裡的產生器執行；編譯中、匯入資產中或進入播放模式時會略過。沒有解析出任何物件，或物件沒有網格的產生器不會產生檔案。只變更 **Width** 或 **Height** 不會改變雜湊，因此請按下 **Generate Icon** 以新尺寸重新算繪。

## MAEX Icon Generator

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator**

此元件會從同一個 GameObject 上的 Modular Avatar 元件取得物件與形狀鍵：

| 來源 | 繪製內容 |
| --- | --- |
| **MA Menu Item** | 同一個 GameObject 上必要。其 `PortableControl.Icon` 會接收產生的圖示。 |
| **MA Object Toggle** | 除非 Menu Item 的控制類型為 **SubMenu**，否則為必要。一般選單項目會繪製切換元件的 **Objects** 清單。若是 **SubMenu**，子物件（包括未啟用物件）上的每個 `ModularAvatarObjectToggle` 會改為貢獻其物件。 |
| **MA Shape Changer** | 選用。每個物件能解析的形狀都會被套用：其形狀鍵名稱與值，或非 **Set** 變更類型時為 `100`。 |

物件上沒有 `ModularAvatarMenuItem` 時，錯誤方塊會顯示 **「找不到 MA Menu Item 元件。」**。當 Menu Item 不是 **SubMenu** 且沒有 `ModularAvatarObjectToggle` 時，第二個錯誤方塊會顯示 **「找不到 MA Object Toggle 元件。」**。這些只是檢視器通知；缺少必要元件時不會產生任何東西。

## MAEX Icon Generator Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Of Reference**

![MAEX Icon Generator Of Reference 檢視器](/modular-avatar-extensions/icon-generator-of-reference.png)

此變體不讀取 Object Toggle 或 Shape Changer，而是算繪明確的參照物件清單，以及來自額外資料的選用形狀鍵值。

- **Object References** 是可重新排序的 `AvatarObjectReference` 項目清單。每個項目相對於元件的物件解析，可以指向虛擬形象上的任何物件。所有解析出的物件會一起算繪。
- 元件仍然需要在同一個 GameObject 上有一個 **Modular Avatar Menu Item**；否則檢視器會顯示 **「找不到 MA Menu Item 元件。」**，且產生的圖示不會被指派到任何選單項目。
- **Add Reference Extra Data...** 會在相同的 GameObject 上新增額外資料元件。**MAEX Extra Data - With Shape Key** 會由這個產生器讀取：其 `ShapeKeyValueReference` 項目會套用到算繪出的複本。

只有同時滿足以下條件的形狀鍵項目會被使用：其 **Reference** 解析到 **Object References** 清單中的某個 GameObject、該物件有 `SkinnedMeshRenderer`，且其 **Shape Key Name** 存在於該渲染器的共用網格上。值為 `0` 或更低者會被忽略。

## MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

這是僅限編輯器的輔助元件，會把另一個產生器產生的圖示指派到其所在 GameObject 上的 Menu Item。它不會算繪任何東西，也沒有自己的設定卡片。

| 欄位 | 說明 |
| --- | --- |
| **Icon Generator** | 來源產生器。接受 `MAEX Icon Generator` 或 `MAEX Icon Generator Of Reference`。 |

此元件需要在同一個 GameObject 上有 **Modular Avatar Menu Item**；否則檢視器會顯示 **「找不到 MA Menu Item 元件。」**。當物件在場景中處於啟用狀態時，只要兩者不同，編輯器就會把來源產生器目前的 **Icon** 貼圖複製到此物件 Menu Item 的 **PortableControl.Icon**。這讓一個產生的圖示可以供多個選單項目共用，而不必複製產生器；複製的指派會儲存在 Menu Item 上。

![MAEX Icon Generator Target 檢視器](/modular-avatar-extensions/icon-generator-target.png)

## 單一物件上的多個產生器

`MAEX Icon Generator` 與 `MAEX Icon Generator Of Reference` 可以同時放在同一個 GameObject 上（每種類型限制每個物件一個）。只有物件上的第一個產生器元件會執行產生；其他產生器會顯示資訊方塊 **「This component is not the first component, icon generation is disabled.」**，且其 **Generate Icon** 按鈕會被停用。作用中的產生器會合併 GameObject 上每個產生器元件的物件與形狀鍵值，並與它們共用產生的圖示貼圖與雜湊。

## MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key 檢視器](/modular-avatar-extensions/extra-data-with-shape-key.png)

此元件為 **MAEX Icon Generator Of Reference** 儲存形狀鍵值。它有一個可重新排序的清單 **Shape Key Values**，每個項目都是一個 `ShapeKeyValueReference`：

- **Reference** —— 指向應設定混合形狀之物件的 `AvatarObjectReference`。
- **Shape Key Name** —— 從參照物件上的 `SkinnedMeshRenderer` 讀取混合形狀名稱的下拉選單。當參照未解析到具有混合形狀的渲染器時下拉選單停用，沒有形狀時以紅色顯示 **Empty**，而當網格已不再包含該形狀時，儲存的名稱會以紅色顯示。
- **Value** —— 在算繪前套用到渲染器複本的混合形狀權重。只有正值會被套用。

只有當參照的物件也列在擁有它的產生器的 **Object References** 清單中時，項目才會被使用。

## 工具選單

套件會在 **Tools &gt; Modular Avatar EX** 下新增圖示維護指令：

| 指令 | 說明 |
| --- | --- |
| **Apply Preset To All Icons** | 把目前選取的 TextureImporter 預設集套用到 `Assets/ModularAvatarExtensionsIconGenerator` 中的每個 `*.png`。沒有選取預設集時不做任何事。 |
| **Force Generate All Icons In Scene** | 以可取消的進度列重新產生已開啟場景中的每個產生器。 |
| **Clean Unused Icons** | 刪除未被記憶體中任何產生器參照，也未被 `Assets` 與 `Packages` 中任何場景或預製體的 `iconName` 欄位參照的已產生圖示。要求 **Project Settings &gt; Editor &gt; Asset Serialization** 設為 **Force Text**。 |
| **Clean Empty Icons** | 刪除無法使用的已產生檔案：名稱不是 40 字元小寫十六進位雜湊、完全透明的 PNG、缺少 PNG 半邊，或沒有對應 `.png` 的孤立 `.asset`。 |

兩個清理指令都會要求確認，並刪除對應的 `.png` 與 `.asset` 配對。

## 算繪細節

元件的編輯器部分由每個產生器共用。算繪圖示時，它會：

- 把每個參照的 GameObject 複製到暫存隱藏根下並啟用複本，因此未啟用的切換物件仍會出現在圖示中。
- 把形狀鍵權重套用到複製的 Skinned Mesh Renderer。只會設定有效形狀索引且權重高於 `0` 的項目。
- 把複本移到圖層 `21`，這是暫存相機剔除遮罩唯一包含的圖層。
- 以面向物件的暫存相機與透明背景，框住合併後的渲染器邊界。
- 算繪到 `2048 x 2048` RGBA 渲染貼圖，讀取像素、裁掉完全透明的邊框，然後把結果縮放到 **Width** 乘 **Height** 並編碼為 PNG。
- 寫入 `<hash>.png` 與 `<hash>.asset`，更新資產上的 `iconNameWithLastTime`，以 Alpha 透明度設定重新匯入 PNG，若選取的預設集目標為 `TextureImporter` 則套用它，最後把貼圖指派到 Menu Item。

只有 GameObject 上的第一個產生器會執行這項工作。同一個物件上的其他產生器元件會複製第一個產生器的貼圖與圖示名稱，而不是算繪自己的。

## 檢視器警告

| 訊息 | 元件 | 出現時機 |
| --- | --- | --- |
| The "MA Menu Item" component was not found. | Icon Generator、Icon Generator Of Reference、Icon Generator Target | GameObject 沒有 `ModularAvatarMenuItem`。 |
| The "MA Object Toggle" component was not found. | Icon Generator | Menu Item 不是 **SubMenu**，且 GameObject 沒有 `ModularAvatarObjectToggle`。 |
| This component is not the first component, icon generation is disabled. | Icon Generator、Icon Generator Of Reference | GameObject 上有另一個產生器元件排在前面。**Generate Icon** 按鈕會停用。 |

Menu Item 與 Object Toggle 警告是錯誤方塊；非第一個元件的通知是資訊方塊。警告僅供顯示：元件仍會向編輯器檢查器註冊，但在加入缺少的元件之前不會解析到任何有效物件。

## 圖示資產與雜湊

`ModularAvatarExtensionsIcon` 是每個已產生 PNG 旁邊的小型 `ScriptableObject`。它儲存兩項狀態：

- 產生器的 `iconName`，即作為 PNG 與資產名稱的 40 字元 SHA-1 雜湊。
- `iconNameWithLastTime`，第二個 SHA-1 雜湊，另外包含每個材質資產與 FBX 檔案的最後寫入時間。

當物件或形狀鍵改變時，產生器會計算新雜湊並算繪新檔案；舊檔案不會自動移除，這正是 **Clean Unused Icons** 的用途。當磁碟上只有 FBX 或材質檔案被修改時，單純雜湊不變但時間戳記雜湊會改變，因此圖示會重新算繪到相同路徑。時間戳記雜湊也是讓產生器能察覺 Unity 之外所做編輯的原因。

建置時，NDMF 流程不會算繪任何東西或讀取這些雜湊；它只會把每個產生器已序列化的 `IconTexture` 複製到相同 GameObject 上 `ModularAvatarMenuItem` 的 `PortableControl.Icon`。Icon Generator Target 項目會在物件於場景中啟用時由編輯器輪詢同步。

## 疑難排解

- **加入元件後沒有出現圖示。** 檢查錯誤方塊：產生器需要在同一個 GameObject 上有 `ModularAvatarMenuItem`，而 `MAEX Icon Generator` 在 Menu Item 不是 **SubMenu** 時還需要 `ModularAvatarObjectToggle`。確認參照能解析到具有含網格渲染器的物件。
- **變更 Width 或 Height 後圖示沒有改變。** 尺寸不屬於雜湊的一部分。按下 **Generate Icon** 以新尺寸重新算繪既有的圖示名稱。
- **編輯模型或材質後圖示沒有改變。** 時間戳記雜湊應該會在下次自動檢查時偵測到（編輯器閒置時每 2 到 10 秒一次）。按下 **Generate Icon** 強制執行，或使用 **Tools &gt; Modular Avatar EX &gt; Force Generate All Icons In Scene**。
- **形狀鍵值沒有作用。** **MAEX Extra Data - With Shape Key** 中參照的物件也必須列在同一個 GameObject 上某個 `MAEX Icon Generator Of Reference` 的 **Object References** 中、必須使用包含該混合形狀的 `SkinnedMeshRenderer`，且必須有正值。
- **產生的圖示被指派到錯誤的項目。** `MAEX Icon Generator` 與 `MAEX Icon Generator Of Reference` 會寫入自己 GameObject 上的 `ModularAvatarMenuItem`。使用 **MAEX Icon Generator Target** 並在其 **Icon Generator** 欄位指定產生器，即可把相同圖示複製到另一個 Menu Item。
- **Clean Unused Icons 拒絕執行。** 把 **Project Settings &gt; Editor &gt; Asset Serialization** 設為 **Force Text**；此指令會掃描序列化的場景與預製體檔案來尋找 `iconName` 參照。

## 需求與限制

- Modular Avatar（`nadena.dev.modular-avatar`）提供 Menu Item、Object Toggle 與 Shape Changer 元件，以及圖示流程所在的 NDMF 建置管線。
- 產生僅限編輯器；PNG 在建置前就已經產生並指派。建置時流程只會把產生器序列化的貼圖參照寫入選單項目。
- 產生與自動檢查只適用於場景物件，不適用於場景外的預製體資產。放在場景中的預製體實例可正常運作。
- 圖示只有在成功產生後才會存在：沒有解析到物件，或只解析到沒有網格的物件的產生器不會寫入任何檔案，且會讓 Menu Item 圖示保持不變。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [虛擬形象與渲染](./Avatar-and-Rendering.md)
