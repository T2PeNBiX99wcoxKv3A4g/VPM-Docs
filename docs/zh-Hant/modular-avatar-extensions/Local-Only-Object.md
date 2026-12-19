# Local Only Object

**MAEX Local Only Object** 是預設的 param-only 元件，會在本機玩家檢視虛擬形象時顯示物件。它只有 **Invert Condition** 開關。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** 新增。

![MAEX Local Only Object 檢視器](/modular-avatar-extensions/local-only-object.png)

它會產生參數 `IsLocal`：

| Invert Condition | 產生的條件 | 行為 |
|------------------|---------------------|----------|
| Off | `IsLocal = 1`（true） | 在預設值 0 時隱藏，在 `IsLocal` 為 1（本機玩家）時顯示。 |
| On | `IsLocal = 0`（false） | 在 `IsLocal` 為 0 時顯示，在 `IsLocal` 為 1 時隱藏。 |

與可設定的元件不同，開關會轉換為產生的 Target Value。它使用與 **Param-Only Object** 相同的 `ParamOnlyObjectPass` 與預覽：物件在建置時被啟用，條件寫入 **Modular Avatar EX: Param Only** FX 圖層，且元件僅限 VRChat 虛擬形象。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
