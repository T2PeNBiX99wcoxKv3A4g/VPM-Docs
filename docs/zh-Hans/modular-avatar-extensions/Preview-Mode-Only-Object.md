# Preview Mode-Only Object

**MAEX Preview Mode-Only Object** 是一个预设的 param-only 组件，由 `PreviewMode` 参数控制。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Preview Mode-Only Object** 添加。

![MAEX Preview Mode-Only Object 检视器](/modular-avatar-extensions/preview-mode-only-object.png)

它生成参数 `PreviewMode`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `PreviewMode = 1`（true） | 在默认值 0 时隐藏，当 `PreviewMode` 为 1 时显示。 |
| 开启 | `PreviewMode = 0`（false） | 当 `PreviewMode` 为 0 时显示，为 1 时隐藏。 |

它共享 **Param-Only Object** 的构建步骤、生成的 FX 层、预览行为和 VRChat 虚拟形象要求。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
