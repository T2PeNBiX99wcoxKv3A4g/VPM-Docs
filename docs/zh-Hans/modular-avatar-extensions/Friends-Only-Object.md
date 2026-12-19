# Friends-Only Object

**MAEX Friends-Only Object** 是一个预设的 param-only 组件，由查看者的好友列表状态控制。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** 添加。

![MAEX Friends-Only Object 检视器](/modular-avatar-extensions/friends-only-object.png)

它生成参数 `IsOnFriendsList`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `IsOnFriendsList = 1`（true） | 在默认值 0 时隐藏，当 `IsOnFriendsList` 为 1 时显示。 |
| 开启 | `IsOnFriendsList = 0`（false） | 当 `IsOnFriendsList` 为 0 时显示，为 1 时隐藏。 |

它共享 **Param-Only Object** 的构建步骤、生成的 FX 层、预览行为和 VRChat 虚拟形象要求。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
