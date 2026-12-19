# MAEX Layer Index Control

**Layer Index Control** 是 Animator 狀態機行為，而不是 GameObject 元件：請透過 Animator 圖層狀態機上的 **Add Behaviour** 選單加入，而不是 **Add Component**。它會在虛擬形象建置所處理的控制器中，將該圖層移到指定的索引。其類別是 `StateMachineBehaviour`，因此會由其建置流程消耗並移除，而不是由 PlatformFinish 元件清理處理。

![MAEX Layer Index Control 檢視器](/modular-avatar-extensions/layer-index-control.png)

檢視器（當選取某圖層的行為時，也會內嵌於 Unity 的 Animator 狀態機檢視器中）包含：

| 控制項 | 用途 |
| --- | --- |
| Move to Top | 將 **Layer Index** 設為 0。 |
| Move Up | 遞減 **Layer Index**，最小停在 0。 |
| Move Down | 遞增 **Layer Index**。 |
| Layer Index | 建置期間要將此圖層移到的圖層索引（0 是最上層圖層）。 |

三個按鈕會記錄復原，並套用到每個選取的控制項。資訊方塊顯示 *「建置期間，此行為附加的動畫圖層會移到所選的圖層索引。」* 下方的提示顯示 *「請將此行為附加到圖層的狀態機。索引 0 是最上層圖層；超出圖層數量的索引會被夾到最接近的有效索引。」*

建置流程是 `LayerIndexControlPass`，在 **Optimizing** 階段於 **Modular Avatar 之後**執行。它僅為 VRChat 虛擬形象（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）編譯與啟用，並使用 `AnimatorServicesContext`。對 Modular Avatar 建置的每個不同控制器：

- 它會掃描每個圖層的狀態機尋找 `ModularAvatarExtensionsLayerIndexControl` 行為。若一個圖層有多個，會記錄非致命的 **Multiple Layer Index Controls** 訊息，並只使用第一個。
- 要求的索引會夾到控制器的有效圖層範圍。若兩個受控制的圖層要求相同的目標索引，後者會被略過並記錄非致命的 **Duplicate Layer Index** 訊息。
- 受控制的圖層會放在其要求的索引。所有未受控制的圖層會依原本的相對順序填入剩餘位置。
- 最後，每個 Layer Index Control 行為都會從圖層的狀態機中移除並銷毀，因此建置後的控制器中不會留下任何行為。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
