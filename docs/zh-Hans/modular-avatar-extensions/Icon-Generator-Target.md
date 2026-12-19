# MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

这是一个仅在编辑器中使用的辅助组件，将另一个生成器生成的图标分配到其所在 GameObject 上的 Menu Item。它不渲染任何内容，也没有自己的设置卡片。

| 字段 | 说明 |
| --- | --- |
| **图标生成器** | 源生成器。接受 `MAEX Icon Generator` 或 `MAEX Icon Generator Of Reference`。 |

该组件需要同一 GameObject 上的 **Modular Avatar Menu Item**；否则检视器会显示 **“未找到 "MA Menu Item" 组件。”**。当对象在场景中处于激活状态时，只要两者不同，编辑器就会将源生成器当前的 **图标** 贴图复制到此对象 Menu Item 的 **PortableControl.Icon**。这样无需复制生成器，就能让多个菜单项共享一个生成的图标；复制后的分配会保存在 Menu Item 上。

![MAEX Icon Generator Target 检视器](/modular-avatar-extensions/icon-generator-target.png)

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [MAEX Icon Generator](./Icon-Generator.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md)
