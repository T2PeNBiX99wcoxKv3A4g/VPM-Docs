# MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key 检视器](/modular-avatar-extensions/extra-data-with-shape-key.png)

此组件为 **MAEX Icon Generator Of Reference** 保存形态键值。它有一个可重排序列表 **形态键值**，其中每个条目都是一个 `ShapeKeyValueReference`：

- **引用** —— 指向应设置混合形状的对象的 `AvatarObjectReference`。
- **形态键名称** —— 从所引用对象上的 `SkinnedMeshRenderer` 读取的混合形状名称下拉菜单。当引用未解析到带有混合形状的渲染器时下拉菜单被禁用，没有形状时显示红色的 **Empty**，当网格不再包含该形状时以红色显示保存的名称。
- **值** —— 在渲染前应用于渲染器克隆对象的混合形状权重。仅应用正值。

仅当所引用对象也列在所属生成器的 **对象引用** 列表中时，条目才会被使用。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Icon Generator](./Icon-Generator.md)
