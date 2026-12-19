# Turn On In Build

**MAEX Turn On In Build** 會在虛擬形象建置期間啟用其 GameObject。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build** 新增。

![MAEX Turn On In Build 檢視器](/modular-avatar-extensions/turn-on-in-build.png)

在 **Settings** 底下：

| 欄位 | 預設值 | 說明 |
|-------|---------|-------------|
| **Is Early** | 關閉 | 在 Modular Avatar 執行之前，於 Generating 階段套用變更。 |
| **Preview** | 開啟 | 也在編輯器中套用變更。 |

資訊方塊顯示：*此物件將在虛擬形象建置過程中啟用。*

**編輯器行為**

**Turn On or Off** NDMF 預覽會從渲染器往上走到虛擬形象根，計算每個渲染器的可見狀態。在每個物件上，它會從設定的啟用狀態開始，先套用 **Preview** 開啟的 **Turn Off In Build**，再套用 **Preview** 開啟的 **Turn On In Build**。因此在同一物件上，開啟會勝過關閉。停用的祖先仍會隱藏其下的所有東西。只有 `MeshRenderer` 與 `SkinnedMeshRenderer` 代理會受影響；場景物件不會被修改，且 **Preview** 關閉的元件會被忽略。

**建置行為**

兩個 turn-in-build 元件由兩個流程處理，用來設定 GameObject 的啟用狀態：

- **Is Early** 開啟：在 **Generating** 階段於 Modular Avatar 讀取虛擬形象啟用狀態之前執行 `TurnInBuildEarlyPass`。
- **Is Early** 關閉：在 **Transforming** 階段於 Modular Avatar 執行之後執行 `TurnInBuildDelayPass`。

每個流程都會尋找虛擬形象根底下的元件，包括停用物件。在單一流程中，**Turn Off** 元件會先套用，**Turn On** 元件其次，因此同時帶有兩者的物件最後會處於啟用狀態。只有在 GameObject 目前狀態不同時才會變更。這些流程在所有平台上執行，不只是 VRChat 虛擬形象。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
