# MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** 會在編輯器中固定物件的局部位置、旋轉與縮放。它是 `[ExecuteInEditMode]` 輔助工具，會在 **Lock** 開啟時於每次更新寫回 transform，且不會為虛擬形象建立執行階段約束。

![MAEX Transform Lock 檢視器](/modular-avatar-extensions/transform-lock.png)

檢視器有一個可摺疊的 **Settings** 區段：

| 欄位 | 用途 |
| --- | --- |
| Lock | 總開關（`isLock`）。關閉時，元件不會更動 transform。開啟後，元件會強制使用下方數值。 |
| Position | 鎖定的局部位置（`lockPosition`）。 |
| Rotation | 鎖定的局部歐拉角（`lockRotation`）。 |
| Scale | 鎖定的局部縮放（`lockScale`）。 |
| Lock Position | 位置 X、Y、Z 的各軸開關。 |
| Lock Rotation | 旋轉 X、Y、Z 的各軸開關。 |
| Lock Scale | 縮放 X、Y、Z 的各軸開關。 |

數值上方有兩個按鈕，會將所有選取物件作為一次可復原的變更來操作：

- **Activate** 將物件目前的局部位置、局部歐拉角與局部縮放快照到欄位中，並開啟 **Lock**。
- **Zero** 將欄位重設為位置 (0, 0, 0)、旋轉 (0, 0, 0) 與縮放 (1, 1, 1)，並開啟 **Lock**。

在編輯器中，`Update` 只會對已啟用 **Lock** 的場景物件執行。它會將每個鎖定的軸與目標比較，並只在不同時寫入局部位置、旋轉或縮放，因此已鎖定的物件不會每幀被重寫。鎖定的旋轉值在比較前會環繞到 0–360，因為 `localEulerAngles` 會以該範圍讀回；這可避免負角度造成無止盡的寫入迴圈。

區段下方會顯示警告：*「'Transform Lock' 僅在編輯器中有效。若要將位置繫結到虛擬形象骨骼，請改用 'Bone Proxy'。」* 沒有建置流程：元件只會從建置後的虛擬形象中移除，因此鎖定的 transform 會是編輯器留在物件上的值，且不會留下任何執行階段行為。當繫結必須存在於建置後的虛擬形象中時，請使用 Modular Avatar Bone Proxy 或其中一個約束包裝器。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
