# Local Only Object

**MAEX Local Only Object** 是一个预设的 param-only 组件，在本地玩家正在查看该虚拟形象时显示对象。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** 添加。

![MAEX Local Only Object 检视器](/modular-avatar-extensions/local-only-object.png)

它生成参数 `IsLocal`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `IsLocal = 1`（true） | 在默认值 0 时隐藏，当 `IsLocal` 为 1（本地玩家）时显示。 |
| 开启 | `IsLocal = 0`（false） | 当 `IsLocal` 为 0 时显示，为 1 时隐藏。 |

与可配置组件不同，该开关会被转换为生成的目标值。它使用与 **Param-Only Object** 相同的 `ParamOnlyObjectPass` 和预览：对象在构建时被激活，条件写入 **Modular Avatar EX: Param Only** FX 层，并且该组件仅适用于 VRChat 虚拟形象。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
