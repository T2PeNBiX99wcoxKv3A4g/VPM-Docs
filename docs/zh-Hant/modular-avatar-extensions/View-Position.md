# MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** 會在編輯器中與建置期間將物件放置在虛擬形象的視角位置。它需要 VRChat SDK 基礎套件（`MAEX_VRCSDK3_BASE`）；未安裝該 SDK 時，元件不存在。

![MAEX View Position 檢視器](/modular-avatar-extensions/view-position.png)

未指派虛擬形象描述元時，檢視器頂端會顯示錯誤說明方塊：*「請在虛擬形象根加入虛擬形象描述元。」* 元件在編輯器中驗證時，會自行從此物件上方的虛擬形象根尋找虛擬形象描述元；沒有需要填寫的描述元欄位。下方 **Settings** 區段包含 **Lock**，這是決定哪些世界位置軸跟隨視角位置的各軸 X/Y/Z 開關（預設全部開啟）。底部的資訊方塊顯示 *「此物件將跟隨視角位置。」*

在編輯器中，`Update` 會在編輯模式下的場景物件上執行（播放模式下不執行）。若找到虛擬形象描述元，它會計算虛擬形象描述元的 `ViewPosition` 在世界空間中的位置，並在 **Lock** 位元開啟的軸上將物件的世界位置移到該處，僅在變更時寫入 transform。

建置步驟是 **Generating** 階段中的 `ViewPositionPass`，僅對 VRChat Avatar 3.0 建置（`VRChatAvatar30`）啟用，且僅在存在 VRChat SDK 基礎套件時編譯。若虛擬形象有任何 View Position 元件，但虛擬形象根上沒有 `VRC_AvatarDescriptor`，會回報 **Avatar Descriptor Not Found** 錯誤並停止。否則它會計算描述元的視角位置，並將每個 View Position 元件 transform 的世界位置設為該點。各軸 **Lock** 只影響編輯器預覽：建置會寫入完整的世界位置。元件會在 PlatformFinish 移除。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
