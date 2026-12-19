# MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** 會修正 Modular Avatar 的 MMD 圖層順序，並寫入使用者命名的參數以回報虛擬形象是否處於 MMD 世界。它只在 Modular Avatar 為虛擬形象建立 MMD 圖層時套用。

![MAEX MMD Layer Fix 檢視器](/modular-avatar-extensions/mmd-layer-fix.png)

檢視器有兩個區段與一個提示：

- **Behaviour**：資訊方塊顯示 *「建置期間，Modular Avatar MMD Control 圖層與 Merge Blend Tree 圖層會被移到圖層索引 2 與 3。缺少的圖層會以虛擬圖層填補，讓索引保持穩定。」*
- **MMD Parameters**：可重新排序的參數項目清單，底部有新增／移除。每一列有一個名稱欄位，以及選擇 Float、Int 或 Bool 的類型欄位。清單支援套件的右鍵選單（Remove、Duplicate、Move Up、Move Down）。其資訊方塊顯示 *「虛擬形象不在 MMD 世界時每個參數為 1，在 MMD 世界時為 0。無論設定何種類型，它都會以 float 加入 FX 控制器，因為狀態是以 float 曲線寫入。」*
- 區段下方的提示顯示 *「僅在 Modular Avatar 為此虛擬形象建立 MMD 圖層時套用。」*

建置步驟是 `MmdLayerFixPass`，在 **Optimizing** 階段於 **Modular Avatar 之後**執行，僅為 VRChat 虛擬形象（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）編譯與啟用，並使用 `AnimatorServicesContext`。

該流程會收集虛擬形象中的每個 MMD Layer Fix 元件，包括停用物件上的。若沒有任何元件則返回。接著它會讀取建置後的 FX 控制器，並在其圖層中搜尋：

- `Modular Avatar: MMD Control`（Modular Avatar 的 MMD 控制圖層，其動作片段會偵測 MMD 世界）。
- `ModularAvatar: Merge Blend Tree`（Modular Avatar 的合併混合樹圖層）。

若沒有 FX 控制器，或兩個圖層都找不到，會回報非致命的 **MMD Layers Not Found** 錯誤並返回。否則：

- **Parameters**：虛擬形象中所有 MMD Layer Fix 元件的參數項目會合併；空白名稱會被忽略，跨元件重複的名稱只會寫入一次。當 MMD Control 圖層存在時，每個具名參數會在 FX 控制器中設為 **Float**、預設值 0（即使其列為 Int 或 Bool，也即使控制器已有該參數），並將值為 1 的常數 float 曲線加入 MMD Control 圖層的偵測動作片段中。因此該參數在控制圖層執行時讀為 1，而在 MMD 世界中 Modular Avatar 的圖層關閉時回到 0。若 MMD Control 圖層沒有動作片段，會記錄非致命的 **MMD Detection Clip Not Found** 錯誤且不寫入任何參數。若有列出參數但缺少 MMD Control 圖層，會記錄非致命的 **MMD Control Layer Not Found** 錯誤。
- **圖層順序**：當 MMD Control 圖層目前位於索引 2 以下（索引大於 2）時，會移到圖層索引 2；當 Merge Blend Tree 圖層目前位於索引 3 以上時，會移到索引 3。需要填補空隙以達到那些索引時，流程會插入名為 `Modular Avatar EX: MMD Dummy` 的虛擬圖層，並帶有自己的虛擬 Bool 參數，讓固定索引保持穩定。已在正確順序的圖層會留在原位。

元件本身會在 PlatformFinish 從建置後的虛擬形象中移除。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
