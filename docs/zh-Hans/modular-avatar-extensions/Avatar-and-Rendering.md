# 虚拟形象与渲染

Modular Avatar Extensions 在 **Add Component** 下的 **Modular Avatar EX** 菜单中包含虚拟形象和渲染辅助组件。它们是构建时辅助工具：将组件添加到虚拟形象对象上，在检视器中配置，效果会在通过 Modular Avatar 的 NDMF 管线构建虚拟形象时应用。

| 组件 | 菜单项 | 可用性 |
| --- | --- | --- |
| Head Chop | **Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** | VRChat SDK 基础包（`com.vrchat.base`） |
| Change Material In Build | **Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** | 始终可用 |
| GPU Instancing | **Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** | 构建步骤需要 VRChat Avatars SDK（`com.vrchat.avatars`） |
| d4rk Avatar Optimizer Exclude | **Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** | 已安装 d4rk Avatar Optimizer（`d4rkpl4y3r.d4rkavataroptimizer`） |

所有四个组件都派生自 `AvatarMaexComponent`，它标记了 `INDMFEditorOnly`，并且每个组件都标记了 `[DisallowMultipleComponent]`。该包最后的构建步骤会从构建后的虚拟形象中移除这些组件，除非组件通过 `DontDestroyOnBuild` 选择保留（这四者中只有 d4rk Avatar Optimizer Exclude 会这样做）。检视器使用该包的 UI Toolkit 布局，并跟随该包语言选择器中选择的语言。

## MAEX Head Chop

![MAEX Head Chop 检视器](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** 添加一个替代 VRChat `VRCHeadChop` 的包装器。它具有与 VRChat 组件相同的设置，区别在于每个目标骨骼都保存为 Modular Avatar 的 `AvatarObjectReference`，而不是直接的 `Transform` 引用。这样，在编辑或合并虚拟形象时，目标会持续跟随它指向的对象，并在构建虚拟形象时解析为真正的 `Transform`。

安装 VRChat SDK 基础包（`MAEX_VRCSDK3_BASE`）时该组件可用。

### 检视器

- **目标骨骼**：可重排序列表，带有添加/移除按钮和多行选择。每个条目描述一个要缩放的骨骼：
  - **变换**：指向要缩放骨骼的 `AvatarObjectReference`。构建虚拟形象时，引用相对于包装器解析。
  - **缩放系数**：0 到 1 的滑块及数字字段。`0` 表示骨骼被完全缩放掉；`1` 保持其正常缩放。
  - **应用条件**：选择何时缩放该条目的弹出菜单。选项为 **Always Apply**、**VR Only** 和 **Non-VR Only**（即 `VRCHeadChop.HeadChopBone.ApplyCondition` 的值）。
- **全局缩放系数**：0 到 1 的滑块及数字字段。它应用于每个目标骨骼：`0` 会将所有目标骨骼缩放掉，而 `1` 让每个骨骼自己的系数决定。默认值为 `1`。

检视器还会显示一个信息框：

> 构建虚拟形象时会转换为 VRC Head Chop 组件。变换是引用，因此会跟随它们指向的对象，此组件上的动画也会转移到转换后的组件。

没有缩放的编辑器预览；效果由构建后虚拟形象中转换得到的 `VRCHeadChop` 应用。

### 构建转换

`HeadChopConvertPass` 将虚拟形象中的每个包装器转换为 `VRCHeadChop`：

- 该步骤在 Modular Avatar 插件之后的 NDMF **Transforming** 阶段运行，平台为 VRChat Avatar 3.0。在 Modular Avatar 之后运行可以让对 Modular Avatar 移动或合并过的对象的引用解析到最终进入构建的对象。
- 它会查找虚拟形象层级中的所有 `ModularAvatarExtensionsHeadChop` 组件，包括未激活对象上的组件。
- 对于每个包装器，它在同一 GameObject 上添加 `VRCHeadChop` 并复制：
  - **目标骨骼** 按相同列表位置和顺序复制。每个条目的引用通过包装器解析为 `Transform`；其 **缩放系数** 和 **应用条件** 也会被复制。缺失的条目使用缩放系数 `0` 和 **Always Apply**。
  - **全局缩放系数** 以及组件的启用状态。
- 随后包装器组件会被销毁，因此构建后的虚拟形象中只保留 `VRCHeadChop`。
- 引用无法解析的条目会作为空条目保留在相同索引处，因此按索引指向目标骨骼的动画曲线仍会指向它原本动画的骨骼。当有目标缺失时，构建会报告一条信息消息：**Head Chop 目标缺失**（A head chop target is missing），详情为“`<object name>`：N 个目标没有对象，因此被留空。”
- 转换期间的异常会以包装器作为上下文对象报告并重新抛出。

### 动画重定向

由于包装器在构建时被销毁，绑定到 `ModularAvatarExtensionsHeadChop` 的动画曲线否则会驱动一个已不存在的组件。该步骤通过构建的 animator 服务收集每个包装器所在 GameObject 的所有动画路径（包括对象被移动前的路径），然后重定向这些路径使用的每个剪辑：

| `ModularAvatarExtensionsHeadChop` 上的曲线 | 在 `VRCHeadChop` 上变为 |
| --- | --- |
| `m_Enabled` | `m_Enabled` |
| `globalScaleFactor` | `globalScaleFactor` |
| `targetBones.Array.size` | `targetBones.Array.size` |
| `targetBones.Array.data[i].scaleFactor` | `targetBones.Array.data[i].scaleFactor` |
| `targetBones.Array.data[i].applyCondition` | `targetBones.Array.data[i].applyCondition` |
| `targetBones.Array.data[i].transform` 或 `targetBones.Array.data[i].transform.targetObject` 上的对象引用曲线 | `targetBones.Array.data[i].transform` 上的对象引用曲线，关键帧值从 `GameObject`、`Transform` 或 `Component` 转换为 `Transform` |

对于每条转换后的曲线，曲线会写入同一对象路径处的 `VRCHeadChop` 绑定，并清除原始的包装器绑定。空的对象引用关键帧保持为空。没有对应项的属性上的曲线保持不动。重定向需要构建的 animator 服务；在不提供这些服务的构建中，包装器仍会被转换，但曲线不会被重定向。

### 转换现有的 VRC Head Chops

也可以将现有的 `VRCHeadChop` 组件反向转换为基于引用的包装器：

- `VRCHeadChop` 组件标题上下文菜单中的 **Convert To MAEX Head Chop** 会转换该组件。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** 转换所选对象下所有有效的 `VRCHeadChop`。它会异步处理这些组件，在组件之间让出执行权以保持编辑器响应，并将工作合并为一个撤销组。成功时会向控制台记录 `[Modular Avatar EX] Converted N head chops to MAEX head chops.`。如果有组件被跳过，对话框会列出数量和前十个问题，每个问题也会作为控制台警告记录。如果没有找到有效组件，会显示对话框说明所选对象下没有可转换的 VRC Head Chop 组件。

转换会在同一 GameObject 上添加 `ModularAvatarExtensionsHeadChop`，将每个变换替换为指向该对象的 `AvatarObjectReference`，复制缩放系数、应用条件、**全局缩放系数** 和启用状态，然后销毁旧的 `VRCHeadChop`。它通过 `Undo` 记录在单个折叠组中，因此一次撤销即可恢复之前的组件。

`VRCHeadChop` 仅在满足以下所有条件时才会被转换：

- 它位于虚拟形象下（否则消息为 `'<name>' is not under an avatar.`）。
- 其 GameObject 还没有 `ModularAvatarExtensionsHeadChop`（否则消息为 `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- 每个非空目标变换都是虚拟形象根对象或其子级。虚拟形象之外的目标会中止转换，并显示 `'<name>': The target transform <transform name> is outside the avatar.` 空目标条目会作为空条目保留在相同索引处。

未传入任何组件时会报告“没有可转换的内容。”

## MAEX Change Material In Build

![MAEX Change Material In Build 检视器](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** 会在构建虚拟形象时替换 `Renderer` 上的材质。将组件放在想要更改材质的 `Renderer` 所在的同一 GameObject 上；组件会在自己的对象上查找 `Renderer`。

检视器显示一个可重排序的材质更改列表（`MaterialChangeData` 条目），底部带有添加和移除按钮。每个条目有两行：

- **插槽选择器**：列出目标 `Renderer` 材质插槽的下拉菜单，格式为 `Element 0: <material name>`（没有材质的插槽为 `Element 0: Empty`）。收起后的字段将选中的插槽显示为 `Element 0`。选择插槽还会用该插槽当前材质填充旁边的预览字段。底层数据保存插槽索引（`MaterialIndex`）。
- **将材质设置为**：用于替换的 `Material` 资源的 Object 字段（不允许场景对象）。它保存在条目的 `Material` 中。
- 两者之间有一个只读 Object 字段，预览当前分配给所选插槽的材质。

如果同一对象上找不到 `Renderer`，每个条目都会显示警告 **未分配渲染器或在目标组件中找不到渲染器。** 组件会保留一个缓存的 `Renderer` 引用，并在组件验证时刷新。在预制体覆盖比较中，自定义 UI 不可用，每个条目会回退到其普通的存储插槽索引和材质字段。

### 构建步骤

`ChangeMaterialInBuildPass` 在 MAEX 插件的 **Generating** 阶段应用更改（该插件在所有平台上运行；此阶段位于 Modular Avatar 的 **Transforming** 阶段之前）：

- 它查找虚拟形象层级中的每个 `ModularAvatarExtensionsChangeMaterialInBuild`，包括未激活对象上的组件，并记录找到的数量。
- 对于每个组件，它通过 `GetComponent<Renderer>()` 获取同一 GameObject 上的 `Renderer`。如果没有，则报告一条非致命错误并跳过该组件：
  - **未找到渲染器**（Renderer Not Found）：“构建时更换材质组件在其对象上没有渲染器。”提示为“请将组件放在您要更改渲染器的对象上。”
- 它读取一次渲染器的 `sharedMaterials`，并按插槽索引对条目去重，仅按 `MaterialIndex` 比较 `MaterialChangeData`。当列表中有多个条目对应同一插槽时，只使用该插槽的第一个条目。
- 索引小于 `0` 或大于等于材质插槽数量的条目会被报告为非致命错误。只报告第一个无效条目，有效条目仍会被应用：
  - **材质索引超出范围**（Material Index Out Of Range）：“材质索引 {0} 超出范围：渲染器有 {1} 个材质插槽。”其中 `{0}` 填入索引，`{1}` 填入插槽数量。提示为“请选择渲染器拥有的插槽，或先为其添加材质。”
- 每个有效条目会将其替换材质写入共享材质数组中该条目的索引处。未留替换材质的条目会将该插槽清除为无材质。更新后的数组通过 `renderer.sharedMaterials` 写回，因此构建后虚拟形象的渲染器使用替换后的材质；项目的源资源和构建之外的场景渲染器不会被修改。

## MAEX GPU Instancing

![MAEX GPU Instancing 检视器](/modular-avatar-extensions/gpu-instancing.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** 在构建虚拟形象时为虚拟形象使用的材质开启 GPU Instancing。该组件没有设置。虚拟形象中任意位置的一个组件会应用于整个虚拟形象，包括未激活对象上的组件；它不需要放在渲染器或任何特定对象上。

检视器显示 **行为** 分区及一个信息框：

> 构建虚拟形象时，它使用的每个材质都会替换为开启了 GPU Instancing 的副本。动画切换到的材质也会涵盖在内，而已经开启 GPU Instancing 的材质保持不变。

下方有一条提示：

> 虚拟形象中任意位置存在一个此组件，就会应用于整个虚拟形象。

### 构建步骤

构建工作由 `GpuInstancingPass` 实现，它仅在安装了 VRChat Avatars SDK（`MAEX_VRCSDK3_AVATARS`）时编译，在 VRChat Avatar 3.0 平台上运行，并使用构建的 animator 服务（`AnimatorServicesContext`）：

- 如果虚拟形象的层级中任意位置都没有 `ModularAvatarExtensionsGpuInstancing` 组件（包括未激活对象），该步骤直接返回，不做任何更改。
- 否则，它会遍历虚拟形象下的每个 `Renderer`（包括未激活的），查看 `renderer.sharedMaterials` 中的每个条目。材质通过以源材质为键的缓存进行解析，因此多个插槽、渲染器或剪辑使用的同一个材质会映射到同一个替换副本：
  - `null` 插槽保持 `null`。
  - 已经将 `enableInstancing` 设为 `true` 的材质原样使用；不会复制或修改。
  - 任何其他材质都会通过 `new Material(material) { enableInstancing = true }` 复制。该副本会注册到构建资源保存器，并在渲染器上替换原始材质。
- 由于材质是与其他所有使用者共享的项目资源，原始材质保持不变；只有副本会用于构建后的虚拟形象。
- 动画剪辑也会涵盖。该步骤解析构建的动画索引中对象引用曲线引用的每个 `Material`，包括只出现在剪辑中而没有任何渲染器使用的材质，然后重写这些曲线，使动画中的材质切换指向副本而不是原始材质。

## MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude 检视器](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** 会标记其所在对象，使 d4rk Avatar Optimizer 不优化该对象。仅当项目中安装了 d4rk Avatar Optimizer 包（`d4rkpl4y3r.d4rkavataroptimizer`）并定义了 `MAEX_D4RK_AVATAR_OPTIMIZER` 时，该组件、其检视器及其补丁才会被编译。该组件没有设置。

其检视器显示单个信息框：

> 此对象将被排除在 d4rk Avatar Optimizer 之外。

### 排除原理

- 该包通过其 Harmony 补丁加载器 `Loader`（限定名 `io.github.ykysnk.modular-avatar-extensions.patches`，显示名 **Modular Avatar Extensions Patches**）注册一个 Harmony 补丁 `D4RkAvatarOptimizerPatches`。该补丁仅在定义了 `MAEX_D4RK_AVATAR_OPTIMIZER` 时加载。
- 该补丁为 `d4rkAvatarOptimizer.GetAllExcludedTransforms` 添加前缀。如果优化器缓存的排除集合（其 `cache_GetAllExcludedTransforms` 字段）已存在，补丁会返回该缓存。否则，它通过反向补丁调用原始方法，然后查找优化器变换下的每个 `ModularAvatarExtensionsD4RkAvatarOptimizerExclude`（包括未激活对象上的组件），并将每个组件的 `Transform` 及其所有后代添加到排除集合后再返回。
- 由于被标记对象的所有后代也会被添加，将组件放在想要保留的最高对象上，就会排除该对象及其下方的一切。
- 与本页其他组件不同，`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` 重写 `DontDestroyOnBuild` 使其返回 `true`，因此构建末尾的包清理步骤不会移除它。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [图标生成器](./Icons.md)
