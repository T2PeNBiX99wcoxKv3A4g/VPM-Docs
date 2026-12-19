# MAEX Phys Bone

![MAEX Phys Bone 檢視器](/modular-avatar-extensions/phys-bone.png)

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone** 新增。此元件會建置成 `VRCPhysBone`。

最上方是 **版本**，提供 VRChat PhysBone 演算法版本（預設為 `Version_1_1`，`Version_1_0` 是較舊版本）。變更版本會開啟警告對話框，說明可能需要調整數值；對話框有 **開啟說明文件** 與 **繼續** 按鈕。版本旁的問號會開啟 PhysBone 版本說明文件。區段標題也附有 **?** 按鈕，會開啟對應的 VRChat PhysBone 說明文件章節。

## 預覽

**預覽** 區段會在編輯器中執行 Phys Bone，而不需進入播放模式。停止時按鈕顯示 **開始預覽**，執行中則顯示 **停止預覽**，而 **套用位置** 在預覽執行期間啟用。每個選取的 Phys Bone 都可以一起預覽。

- **開始預覽**／**停止預覽** 會開始或停止所選包裝元件的模擬。
- 執行期間，可在 Scene 檢視中拖曳骨骼來拉扯它；放開時按住 **Shift** 可讓它保持在拖曳後的姿勢。
- **停止預覽** 會把每根骨骼還原成原始 Transform。
- **套用位置** 會把骨骼目前的姿勢保留為一次可復原的變更，並停止預覽。

預覽會在指令碼重新載入或進入播放模式時自動停止。

## Transform

| 欄位 | 控制內容 |
| --- | --- |
| **根 Transform** | 骨骼鏈根骨骼的物件參照。 |
| **忽略 Transform** | 可重新排序的物件參照清單，這些物件會從骨骼鏈中排除。 |
| **忽略其他 Phys Bone** | 忽略虛擬形象上其他 Phys Bone 的根。預設開啟。 |
| **端點位置** | 末端骨骼的選用端點偏移。 |
| **多子物件類型** | 具有多個子物件時分支的處理方式：**忽略**、**第一個** 或 **平均**。 |

## 作用力

**積分類型** 可選 **簡化** 或 **進階**。**拉力**、**彈力**、**剛度**、**重力**、**重力衰減** 與 **不動性** 都以 `0`–`1` 滑桿搭配輸入框顯示。**不動類型** 可選 **所有運動** 或 **世界**。預設作用力為拉力、彈力與剛度 `0.2`；重力與不動性從 `0` 開始。

## 限制

**限制類型** 可選 **無**、**角度**、**極性** 或 **鉸鏈**，預設為 **無**。**最大角度 X** 與 **最大角度 Z** 是從 `45` 開始的 `0`–`180` 滑桿。**限制旋轉** 與 **靜態凍結軸** 是 `Vector3` 欄位。

## 碰撞

**半徑** 是骨骼鏈的碰撞半徑（預設 `0`）。**允許碰撞** 是 `AdvancedBool`，值為 **False**、**True** 與 **Other**。巢狀的 **碰撞篩選** 區段包含 **允許自身**、**允許他人** 與 **內容類型**；當 **允許碰撞** 為 **Other** 時顯示，而兩個允許開關只在 **內容類型** 包含 **Avatar** 時另外顯示。**內容類型** 提供 **Nothing**、**Avatar**、**World**、**Avatar + World**、**Everything** 與 **Custom**。

**碰撞體** 是可重新排序的物件參照清單。建置時，每個參照會解析到該物件上的 `VRCPhysBoneColliderBase`；沒有目標或沒有碰撞體元件的參照會略過並記錄訊息。允許碰撞預設為 **True**，篩選器允許自身與他人以及所有內容類型。

## 拉伸與壓縮

**拉伸運動** 是 `0`–`1` 滑桿；**最大拉伸** 是浮點數（預設 `0`）；**最大壓縮** 是 `0`–`1` 滑桿（預設 `0`）。

## 抓取與擺姿

**允許抓取** 與 **允許擺姿** 是 `AdvancedBool` 欄位，預設皆為 **True**。各自有巢狀的篩選區段（**抓取篩選**、**姿態篩選**），會在權限為 **Other** 時出現，內容包含 **允許自身** 與 **允許他人**。**抓取移動** 是從 `0` 到 `1` 的滑桿（預設 `0.5`），**吸附至手部** 是開關（預設關閉）。

## 選項

- **參數**：選用的 Phys Bone 參數名稱（預設空白）。
- **受動畫控制**：只有在受此元件影響的骨骼 Transform 有動畫時才啟用。開關下方的警告說明方塊提醒保持關閉對效能較好。
- **停用時重設**：停用時重設 Phys Bone。

## 可製作動畫的曲線

每個可製作動畫的值旁邊都有一個小 **C** 按鈕（在拉力、彈力、半徑與最大角度等數值列上，有曲線時會變成 **X**）。按下 **C** 會新增預設的常數曲線並在下方顯示曲線列；按下 **X** 會移除曲線。針對 **限制旋轉**，會顯示三條標示為 **XYZ** 的曲線。空白的曲線表示使用單純的欄位值。

## Gizmos

**顯示 Gizmos** 切換 Scene 檢視中的繪製。**Gizmo 色彩** 預設為白色，**骨骼不透明度** 與 **限制不透明度** 預設為 `0.5`。Gizmo 會像 VRChat 元件一樣繪製骨骼鏈——骨骼線、碰撞膠囊、限制形狀與 Phys Bone 使用的碰撞體——並沿著骨骼鏈套用半徑與限制曲線。

## 轉換為 VRCPhysBone

建置時，流程會在 GameObject 上新增 `VRCPhysBone`，依名稱複製相符欄位（包括 **參數**、曲線、篩選器與 Gizmo 設定），把 **根 Transform** 解析成 Transform（若參照沒有解析到任何東西，則退回包裝元件自己的 Transform），解析 **忽略 Transform**，並把每個 **碰撞體** 項目解析成 `VRCPhysBoneColliderBase`。如果解析後缺少碰撞體，建置會記錄非致命訊息。如果 GameObject 已經有 `VRCPhysBone`，包裝元件會以非致命訊息略過並移除。

## 轉換既有的 VRChat 動態元件

你可以把既有的 VRChat 動態元件轉換成包裝元件，不必等到建置。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender` 與 `VRCContactReceiver` 上的元件內容選單提供 **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender** 與 **Convert To MAEX Contact Receiver**。**GameObject &gt; Modular Avatar EX** 下的批次項目會轉換選取範圍下的每個相符元件：**Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX** 與 **Convert Contact Receivers To MAEX**。

轉換會依名稱複製 VRChat 元件的值，把 Transform 參照轉換成物件參照，並以包裝元件取代 VRChat 元件。GameObject 上對應的 Root Transform Path 包裝元件（若有）會被移除，因為包裝元件直接持有參照。當沒有可轉換的內容、物件已經有包裝元件，或物件不在虛擬形象下時，轉換會被拒絕並回報；虛擬形象外的 Transform、忽略 Transform 或碰撞體參照也會拒絕轉換，以免遺失。同一個 GameObject 已經有相符的 MAEX 包裝元件時，會以錯誤拒絕轉換。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
