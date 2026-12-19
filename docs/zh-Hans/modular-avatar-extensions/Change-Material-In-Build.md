# MAEX Change Material In Build（已弃用）

![MAEX Change Material In Build 检视器](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** 已弃用，并已从 Add Component 菜单中隐藏。请改用 Modular Avatar 的 **MA Material Swap**（`ModularAvatarMaterialSwap`）：它是一个响应式组件，因此适用于 Modular Avatar 的响应式对象系统，并可通过 Modular Avatar 的开关（Toggle）控制。

检视器顶部会显示 **已弃用的组件** 提示，以及一个 **替换为 MA Material Swap** 按钮。该提示和按钮由包中可复用的 `MaexDeprecationNotice` UI 元素构建。点击按钮会将每个选中的组件替换为同一 GameObject 上的 `ModularAvatarMaterialSwap`，并在一次撤销组中移除已弃用的组件：

- **Root** 设为指向同一 GameObject 的 `AvatarObjectReference`，因此交换只应用于该对象及其子级。
- **Swaps** 会为每个被替换的插槽添加一个条目，将当前分配给该插槽的材质（`From`）映射到替换材质（`To`）。
- **Quick Swap Mode** 设为 **None**。

如果组件的 GameObject 上没有 `Renderer`，则没有可用作 `From` 的插槽材质，按钮会被禁用。

由于 `ModularAvatarMaterialSwap` 按材质资源引用而不是插槽索引进行匹配，**Root** 下所有使用同一 `From` 材质的插槽（以及子渲染器）都会获得相同的 `To` 材质。如果同一材质出现在多个需要不同替换的插槽中，或者只想更改一个插槽或对象，请在替换后调整生成的交换项；Modular Avatar 的 **MA Material Setter** 可通过 `MaterialIndex` 指定特定的渲染器插槽。

现有组件出于向后兼容性仍可继续工作。

检视器显示一个可重排序的材质更改列表（`MaterialChangeData` 条目），底部带有添加和移除按钮。每个条目有两行：

- **插槽选择器**：列出目标 `Renderer` 材质插槽的下拉菜单，格式为 `Element 0: <material name>`（没有材质的插槽为 `Element 0: Empty`）。收起后的字段将选中的插槽显示为 `Element 0`。选择插槽还会用该插槽当前材质填充旁边的预览字段。底层数据保存插槽索引（`MaterialIndex`）。
- **将材质设置为**：用于替换的 `Material` 资源的 Object 字段（不允许场景对象）。它保存在条目的 `Material` 中。
- 两者之间有一个只读 Object 字段，预览当前分配给所选插槽的材质。

如果同一对象上找不到 `Renderer`，每个条目都会显示警告 **未分配渲染器或在目标组件中找不到渲染器。** 组件会保留一个缓存的 `Renderer` 引用，并在组件验证时刷新。在预制体覆盖比较中，自定义 UI 不可用，每个条目会回退到其普通的存储插槽索引和材质字段。

## 旧版构建步骤

`ChangeMaterialInBuildPass` 在 MAEX 插件的 **Generating** 阶段应用更改（该插件在所有平台上运行；此阶段位于 Modular Avatar 的 **Transforming** 阶段之前）：

- 它查找虚拟形象层级中的每个 `ModularAvatarExtensionsChangeMaterialInBuild`，包括未激活对象上的组件，并记录找到的数量。
- 对于每个组件，它通过 `GetComponent<Renderer>()` 获取同一 GameObject 上的 `Renderer`。如果没有，则报告一条非致命错误并跳过该组件：
  - **未找到渲染器**（Renderer Not Found）：“构建时更换材质组件在其对象上没有渲染器。”提示为“请将组件放在您要更改渲染器的对象上。”
- 它读取一次渲染器的 `sharedMaterials`，并按插槽索引对条目去重，仅按 `MaterialIndex` 比较 `MaterialChangeData`。当列表中有多个条目对应同一插槽时，只使用该插槽的第一个条目。
- 索引小于 `0` 或大于等于材质插槽数量的条目会被报告为非致命错误。只报告第一个无效条目，有效条目仍会被应用：
  - **材质索引超出范围**（Material Index Out Of Range）：“材质索引 {0} 超出范围：渲染器有 {1} 个材质插槽。”其中 `{0}` 填入索引，`{1}` 填入插槽数量。提示为“请选择渲染器拥有的插槽，或先为其添加材质。”
- 每个有效条目会将其替换材质写入共享材质数组中该条目的索引处。未留替换材质的条目会将该插槽清除为无材质。更新后的数组通过 `renderer.sharedMaterials` 写回，因此构建后虚拟形象的渲染器使用替换后的材质；项目的源资源和构建之外的场景渲染器不会被修改。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
