# MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** 會在編輯器中讓物件跟隨另一個物件的 transform，並提供選用的位移與各軸鎖定。與 Transform Lock 一樣，它是沒有建置流程的僅限編輯器輔助工具。

![MAEX Transform Follower 檢視器](/modular-avatar-extensions/transform-follower.png)

最上方是 **Activate** 與 **Zero**，接著是 **References** 區段與可摺疊的 **Settings** 區段。

| 欄位 | 區段 | 用途 |
| --- | --- | --- |
| Active | References | 開啟或關閉跟隨（`isActive`）。關閉時，物件會留在原地。預設為開啟。 |
| Target | References | 要跟隨的物件（`reference`，一個從虛擬形象根解析的 AvatarObjectReference）。 |
| Lock | Settings | 開啟時，位移會保持固定，元件會持續將物件驅動到這些位移。關閉時，在編輯器中移動物件會把移動重新烘入位移中，因此物件會留在你放置的位置。 |
| Position Offset | Settings | 目標局部空間中相對於目標的位移；會受到目標的旋轉與縮放影響。 |
| Rotation Offset | Settings | 套用在目標旋轉之上的歐拉旋轉位移。 |
| Scale Offset | Settings | 目標失真（世界）縮放的比例乘數。 |
| Lock Position | Settings | 位置 X、Y、Z 的各軸開關。 |
| Lock Rotation | Settings | 旋轉 X、Y、Z 的各軸開關。 |
| Lock Scale | Settings | 縮放 X、Y、Z 的各軸開關。 |
| Position Decimal Places | Settings | 位置的四捨五入小數位數，0–6，預設 4。 |
| Rotation Decimal Places | Settings | 旋轉的四捨五入小數位數，0–6，預設 4。 |
| Scale Decimal Places | Settings | 縮放的四捨五入小數位數，0–6，預設 4。 |

在編輯器中，當物件是場景物件且 **Active** 開啟時，元件會執行 `Update`。它會解析 **Target**，然後套用位移：位置為目標對 **Position Offset** 套用 `TransformPoint` 的結果，旋轉為目標旋轉乘上歐拉 **Rotation Offset**，縮放為目標失真縮放逐分量乘上 **Scale Offset**。每個結果都會四捨五入到其小數位數設定，且只在鎖定開啟的軸上寫入，而且僅在數值實際變更時寫入。旋轉比較使用角度容差，因此環繞的歐拉值不會每幀將場景標記為已修改。

當 **Lock** 關閉時，元件會偵測到物件在上次套用後被其他東西移動，並依據物件目前相對於目標的世界姿態重新計算位移。當 **Lock** 開啟時，三個位移欄位在檢視器中會停用，而鎖定軸與小數位數滑桿仍可編輯，因為它們不是位移。

按鈕行為如下：

- **Activate** 會先尋找 Bone Proxy（見下方），依據物件目前相對於目標的姿態重新計算位移，然後同時開啟 **Active** 與 **Lock**。若沒有可用的目標，則直接返回，不變更位移或旗標。
- **Zero** 會將位置與旋轉位移歸零，將縮放位移設為 (1, 1, 1)，並開啟 **Active** 與 **Lock**。

如果同一物件上有 `ModularAvatarBoneProxy` 且設有目標，元件的變更鉤子會將 Bone Proxy 的目標複製到 **Target**，並將 Bone Proxy 的附加模式設為 `AsChildKeepWorldPose`。在檢視器中，**Target** 欄位會隱藏，改為顯示資訊方塊：*「偵測到 Bone Proxy 元件。目標將跟隨 Bone Proxy 的目標。」* 否則會使用套件的物件參照選擇器顯示 **Target** 欄位。

底部會顯示警告：*「'Transform Follower' 僅在編輯器中有效。若要將位置繫結到虛擬形象骨骼，請改用 'Bone Proxy'。」* 沒有建置流程；元件會從建置後的虛擬形象中移除，而物件只會保留編輯器最後給予的 transform。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
