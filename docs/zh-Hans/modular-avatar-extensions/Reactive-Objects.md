# 响应式对象

**Modular Avatar EX** 菜单添加了响应式组件和构建状态组件，它们会在构建时或编辑期间更改 GameObject 的激活状态。这些组件涵盖由虚拟形象参数驱动的条件、在构建时开启或关闭对象、将仅编辑器辅助对象排除在构建之外，以及在编辑时临时禁用约束。

所有这些组件都从 **Add Component &gt; Modular Avatar EX &gt; ...** 添加，并会在构建结束时从虚拟形象中移除。

## Param-Only Object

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

## Local Only Object

**MAEX Local Only Object** 是一个预设的 param-only 组件，在本地玩家正在查看该虚拟形象时显示对象。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** 添加。

![MAEX Local Only Object 检视器](/modular-avatar-extensions/local-only-object.png)

它生成参数 `IsLocal`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `IsLocal = 1`（true） | 在默认值 0 时隐藏，当 `IsLocal` 为 1（本地玩家）时显示。 |
| 开启 | `IsLocal = 0`（false） | 当 `IsLocal` 为 0 时显示，为 1 时隐藏。 |

与可配置组件不同，该开关会被转换为生成的目标值。它使用与 **Param-Only Object** 相同的 `ParamOnlyObjectPass` 和预览：对象在构建时被激活，条件写入 **Modular Avatar EX: Param Only** FX 层，并且该组件仅适用于 VRChat 虚拟形象。

## Friends-Only Object

**MAEX Friends-Only Object** 是一个预设的 param-only 组件，由查看者的好友列表状态控制。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** 添加。

![MAEX Friends-Only Object 检视器](/modular-avatar-extensions/friends-only-object.png)

它生成参数 `IsOnFriendsList`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `IsOnFriendsList = 1`（true） | 在默认值 0 时隐藏，当 `IsOnFriendsList` 为 1 时显示。 |
| 开启 | `IsOnFriendsList = 0`（false） | 当 `IsOnFriendsList` 为 0 时显示，为 1 时隐藏。 |

它共享 **Param-Only Object** 的构建步骤、生成的 FX 层、预览行为和 VRChat 虚拟形象要求。

## Preview Mode-Only Object

**MAEX Preview Mode-Only Object** 是一个预设的 param-only 组件，由 `PreviewMode` 参数控制。它只有 **反转条件** 开关。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Preview Mode-Only Object** 添加。

![MAEX Preview Mode-Only Object 检视器](/modular-avatar-extensions/preview-mode-only-object.png)

它生成参数 `PreviewMode`：

| 反转条件 | 生成的条件 | 行为 |
|------------------|---------------------|----------|
| 关闭 | `PreviewMode = 1`（true） | 在默认值 0 时隐藏，当 `PreviewMode` 为 1 时显示。 |
| 开启 | `PreviewMode = 0`（false） | 当 `PreviewMode` 为 0 时显示，为 1 时隐藏。 |

它共享 **Param-Only Object** 的构建步骤、生成的 FX 层、预览行为和 VRChat 虚拟形象要求。

## Turn On In Build

**MAEX Turn On In Build** 会在虚拟形象构建期间激活其 GameObject。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build** 添加。

![MAEX Turn On In Build 检视器](/modular-avatar-extensions/turn-on-in-build.png)

在 **设置** 下：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| **Is Early** | 关闭 | 在 Generating 阶段、Modular Avatar 运行之前应用更改。 |
| **预览** | 开启 | 同时也在编辑器中应用更改。 |

信息框显示：*此对象将在虚拟形象构建过程中启用。*

**编辑器行为**

**Turn On or Off** NDMF 预览会从渲染器向上走到虚拟形象根对象，以计算每个渲染器的可见状态。在每个对象上，它从已设置的激活状态开始，先应用开启了 **预览** 的 **Turn Off In Build**，再应用开启了 **预览** 的 **Turn On In Build**。因此在同一对象上，开启优先于关闭。被禁用的祖先仍会隐藏其下的所有内容。只有 `MeshRenderer` 和 `SkinnedMeshRenderer` 代理会受影响；场景对象不会被修改，**预览** 关闭的组件会被忽略。

**构建行为**

两个 turn-in-build 组件由两个设置 GameObject 激活状态的步骤处理：

- **Is Early** 开启：在 **Generating** 阶段运行 `TurnInBuildEarlyPass`，位于 Modular Avatar 读取虚拟形象激活状态之前。
- **Is Early** 关闭：在 **Transforming** 阶段运行 `TurnInBuildDelayPass`，位于 Modular Avatar 运行之后。

每个步骤都会查找虚拟形象根对象下的组件，包括未激活对象上的组件。在同一步骤中，**Turn Off** 组件先应用，**Turn On** 组件后应用，因此同时带有两者的对象最终会处于激活状态。只有在当前状态不同时才会更改 GameObject。这些步骤在所有平台上运行，不仅限于 VRChat 虚拟形象。

## Turn Off In Build

**MAEX Turn Off In Build** 会在虚拟形象构建期间停用其 GameObject。它是 **Turn On In Build** 的反向操作。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** 添加。

![MAEX Turn Off In Build 检视器](/modular-avatar-extensions/turn-off-in-build.png)

在 **设置** 下它具有相同的字段：**Is Early**（默认关闭）和 **预览**（默认开启）。信息框显示：*此对象将在虚拟形象构建过程中禁用。*

**编辑器行为**

当对象或其任意祖先通过开启了 **预览** 的组件关闭时，**Turn On or Off** 预览会隐藏渲染器。与 **Turn On In Build** 一样，同一对象上的 **Turn On In Build** 优先于该组件，而开启子对象不会覆盖未激活的父对象。

**构建行为**

它使用与 **Turn On In Build** 相同的两个步骤。**Is Early** 开启时，对象在 **Generating** 阶段、Modular Avatar 之前被停用；关闭时，对象在 **Transforming** 阶段、Modular Avatar 之后被停用。两种情况下搜索都会包含未激活对象。

## Editor Only

**MAEX Editor Only** 标记编辑器辅助对象，并从构建中移除其 Bone Proxy 和约束。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Editor Only** 添加。

![MAEX Editor Only 检视器](/modular-avatar-extensions/editor-only.png)

该组件没有字段，只有一个信息框：*此对象将被标记为仅编辑器对象，所有 Bone Proxy 和约束都会被移除。如果你希望在构建期间移除此对象，请将其标签改为 'EditorOnly'。*

**构建行为**

`EditorOnlyPass` 在 **Generating** 阶段运行，位于 Modular Avatar 之前。对于虚拟形象根对象下的每个 **MAEX Editor Only**（包括未激活对象），它会从同一个 GameObject 上移除以下组件：

- Modular Avatar 的 `ModularAvatarBoneProxy`
- 本包的约束包装器（`ModularAvatarExtensionsConstraintBase`）
- VRChat 约束组件（`VRCConstraintBase`），在存在 VRChat SDK 时
- Unity 约束组件（`IConstraint`），例如内置约束

该步骤不会删除 GameObject、其子级或其渲染器，也不会更改其标签。如果希望对象从构建中移除，请为其添加 `EditorOnly` 标签。

## Constraint Disabler

**MAEX Constraint Disabler** 在编辑时关闭约束，并在构建期间重新开启，因此约束在编辑器中不会移动对象，但在构建后的虚拟形象中仍然生效。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler** 添加。菜单项 **GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** 会为选中的 GameObject 及其子级上找到的每个约束添加一个该组件，跳过已有该组件的对象；当没有任何约束或所有约束都已覆盖时，它会显示一个对话框。

![MAEX Constraint Disabler 检视器](/modular-avatar-extensions/constraint-disabler.png)

在 **设置** 下：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| **约束** | 自动填充 | 要禁用的约束组件。如果为空，在验证组件时会选择同一 GameObject 上的第一个约束。 |
| **启用** | 开启 | 关闭时，该禁用器不执行任何操作，在编辑器中和构建时都保持约束原样。 |

信息框显示：*该约束将在构建前被禁用，并在构建期间重新启用。*

**编辑器行为**

当组件在播放模式之外通过验证或编辑且 **启用** 开启时，它会禁用目标约束：VRChat 约束的 `IsActive` 设为 false，本包的约束包装器的 `isActive` 设为 false，Unity 约束的 `constraintActive` 属性设为 false。这会阻止约束在虚拟形象组装期间求解并写入变换。该字段接受 **约束** 组件；当指定的组件不受支持时，会显示验证错误 **目标组件不是约束组件**（The target component is not a constraint component）；当有效约束位于同一 GameObject 上且是那里唯一的约束时，该字段会被隐藏。

**构建行为**

`ConstraintDisablerPass` 在 **Generating** 阶段运行，仅适用于 VRChat 虚拟形象，位于约束包装器被转换之前。

- **启用** 关闭的禁用器会被跳过。
- 目标缺失时报告错误 **未找到约束**（Constraint Not Found）（*无法找到约束组件。*）。
- VRChat 约束通过 `IsActive = true` 启用，本包的约束包装器通过 `isActive = true` 启用，Unity 约束通过其激活属性设置 `constraintActive = true` 启用。
- 任何其他组件类型都会报告 **未知约束类型**（Unknown Constraint Type）（*目标组件不是约束组件。*）。

由于该步骤在转换步骤之前运行，在此处恢复的包装器会在构建后的虚拟形象中成为启用的约束。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束](./Constraints.md)
