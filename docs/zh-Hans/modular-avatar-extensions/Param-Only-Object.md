# Param-Only Object

**MAEX Param-Only Object** 使用 Animator 参数控制对象的可见性，无需 Modular Avatar 的 Object Toggle 或手写动画。在构建期间，对象会被激活，并添加一个 FX 层，在参数条件不满足时隐藏该对象。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Param-Only Object** 添加。

![MAEX Param-Only Object 检视器](/modular-avatar-extensions/param-only-object.png)

| 字段 | 描述 |
|-------|-------------|
| **反转条件** | 存储在组件上（`reverse`）。在当前构建步骤和预览中不会读取该值；条件方向由每个条目的 **目标值** 决定。使用目标值 0（或下面的变体之一）即可反转条件。 |
| 参数列表 | 带有 **+** / **-** 按钮的可重新排序列表。空列表显示 **列表为空**。每个条目存储一个参数名称、一个类型（**Float**、**Int** 或 **Bool**）以及一个按对应字段类型（浮点、整数或开关）绘制的 **目标值**。 |

对象上的所有参数会跨同一 GameObject 上的每个 param-only 组件合并；重复的参数名保留第一个条目。只有当列出的所有条件都满足时，对象才可见。

**编辑器行为**

NDMF 预览会在每个参数都取默认值 0 时渲染对象的默认可见性。当任意条件具有正的 **目标值** 时，它会隐藏 `MeshRenderer` 或 `SkinnedMeshRenderer` 代理，并遵循对象及其祖先已设置的激活状态。预览由 **Param Only Object** 预览开关控制，不会更改场景对象的激活状态。

**构建行为**

`ParamOnlyObjectPass` 在 **Transforming** 阶段运行，位于 Modular Avatar 之前，仅适用于 VRChat 虚拟形象。

- 每个目标对象都会被激活，以便生成的动画可以隐藏它。
- 该步骤收集对象上的所有参数；对于没有任何条目的对象，会报告非致命的 **没有参数**（No Parameters）错误并跳过。缺少 GameObject 时会报告 **缺少 GameObject**（Game Object Is Missing）。
- 它会添加 FX 层 **Modular Avatar EX: Param Only**（Override，权重 1），其默认状态包含一个直接混合树。每个条件都是针对其参数的一维混合树，在共享的空剪辑与一个将 `m_IsActive` 设为 0 的剪辑之间混合。所有子节点都由 Modular Avatar 内部的 `__ModularAvatarInternal/One` 参数加权。
- 正的 **目标值** 会在参数值为 0 时隐藏对象，并在参数达到目标值后显示它；目标值为 0 时，会在参数达到 1 后隐藏对象。
- FX 控制器中缺失的参数会声明为 **Float**，默认值为 0。存储的 **Float/Int/Bool** 类型只决定 **目标值** 的检视器编辑器类型。
- 如果虚拟形象没有 FX 控制器，对象会被激活但不会生成图层，因此它们会保持可见。

需要 VRChat 虚拟形象；该步骤仅针对 VRChat Avatar 3.0 平台注册。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
