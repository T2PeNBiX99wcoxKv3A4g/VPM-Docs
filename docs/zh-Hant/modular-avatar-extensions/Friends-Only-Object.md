# Friends-Only Object

**MAEX Friends-Only Object** 是預設的 param-only 元件，由檢視者是否在好友清單中的狀態控制。它只有 **Invert Condition** 開關。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** 新增。

![MAEX Friends-Only Object 檢視器](/modular-avatar-extensions/friends-only-object.png)

它會產生參數 `IsOnFriendsList`：

| Invert Condition | 產生的條件 | 行為 |
|------------------|---------------------|----------|
| Off | `IsOnFriendsList = 1`（true） | 在預設值 0 時隱藏，在 `IsOnFriendsList` 為 1 時顯示。 |
| On | `IsOnFriendsList = 0`（false） | 在 `IsOnFriendsList` 為 0 時顯示，在 `IsOnFriendsList` 為 1 時隱藏。 |

它共用 **Param-Only Object** 的建置流程、產生的 FX 圖層、預覽行為與 VRChat 虛擬形象需求。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
