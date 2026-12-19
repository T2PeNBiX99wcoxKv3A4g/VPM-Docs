# 变换与层级

本页介绍从 **Modular Avatar EX** 菜单添加的变换、层级、名称、缩放和 Animator 层相关组件：
Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control 和 MMD Layer Fix。
其中大多数通过 **Add Component &gt; Modular Avatar EX** 添加到 GameObject。例外的是 **Layer Index Control**：它是一个 Animator 状态机行为，附加到 Animator 层的状态机上，而不是普通的 GameObject 组件。

除 Layer Index Control 外，本页的每个组件都派生自共享的 `AvatarMaexComponent`。它的检视器使用 UI Toolkit 绘制，各分区的展开/折叠状态保存在组件上，因此切换分区可能会将预制体实例标记为已修改。构建过程通过 Modular Avatar 的 NDMF 管线（`io.github.ykysnk.ModularAvatarExtensions`）执行，所有 MAEX 组件都会在 PlatformFinish 时从构建后的虚拟形象中移除。Transform Lock 和 Transform Follower 是仅在编辑器中使用的辅助工具，完全没有构建步骤。

## MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** 会在编辑器中固定对象的局部位置、旋转和缩放。它是一个 `[ExecuteInEditMode]` 辅助组件，在 **锁定** 开启时每次更新都会写回变换，并且不会为虚拟形象创建运行时约束。

![MAEX Transform Lock 检视器](/modular-avatar-extensions/transform-lock.png)

检视器包含一个可折叠的 **设置** 分区：

| 字段 | 用途 |
| --- | --- |
| 锁定 | 总开关（`isLock`）。关闭时，该组件不会改动变换。开启后会强制使用下方的值。 |
| 位置 | 锁定的局部位置（`lockPosition`）。 |
| 旋转 | 锁定的局部欧拉角（`lockRotation`）。 |
| 缩放 | 锁定的局部缩放（`lockScale`）。 |
| 锁定位置 | 位置的 X、Y、Z 分轴开关。 |
| 锁定旋转 | 旋转的 X、Y、Z 分轴开关。 |
| 锁定缩放 | 缩放的 X、Y、Z 分轴开关。 |

数值上方有两个按钮，会将所有选中对象作为一次可撤销的更改进行处理：

- **激活** 将对象当前的局部位置、局部欧拉角和局部缩放快照到字段中，并开启 **锁定**。
- **归零** 将字段重置为位置 (0, 0, 0)、旋转 (0, 0, 0) 和缩放 (1, 1, 1)，并开启 **锁定**。

在编辑器中，`Update` 只会在已启用 **锁定** 的场景对象上运行。它会逐个比较每个锁定的轴与目标值，仅当二者不同时才写入局部位置、旋转或缩放，因此已经锁定的对象不会每帧都被重写。锁定的旋转值在比较前会规整到 0–360，因为 `localEulerAngles` 读回时就在该范围内；这样可以避免负角度导致无限写入循环。

分区下方会显示一条警告：*“'Transform Lock' 仅在编辑器中有效。要将位置绑定到虚拟形象的骨骼，请改用 'Bone Proxy'。”* 该组件没有构建步骤：它只会从构建后的虚拟形象中移除，因此锁定的变换就是编辑器留在对象上的值，不会保留任何运行时行为。如果绑定必须存在于构建后的虚拟形象中，请使用 Modular Avatar 的 Bone Proxy 或某个约束包装器。

## MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** 会让对象在编辑器中跟随另一个对象的变换，支持偏移量和分轴锁定。与 Transform Lock 一样，它是仅在编辑器中使用的辅助工具，没有构建步骤。

![MAEX Transform Follower 检视器](/modular-avatar-extensions/transform-follower.png)

顶部是 **激活** 和 **归零**，下面是 **引用** 分区和可折叠的 **设置** 分区。

| 字段 | 分区 | 用途 |
| --- | --- | --- |
| 启用 | 引用 | 开启或关闭跟随（`isActive`）。关闭时，对象保持在当前位置。默认开启。 |
| 目标 | 引用 | 要跟随的对象（`reference`，从虚拟形象根对象解析的 AvatarObjectReference）。 |
| 锁定 | 设置 | 开启时，偏移量保持固定，组件会持续将对象驱动到这些偏移量。关闭时，在编辑器中移动对象会把移动量重新烘焙进偏移量，因此对象会停在你放置的位置。 |
| 位置偏移 | 设置 | 在目标局部空间中相对目标的偏移；它会按照目标进行旋转和缩放。 |
| 旋转偏移 | 设置 | 叠加在目标旋转之上的欧拉旋转偏移。 |
| 缩放偏移 | 设置 | 目标有损（世界）缩放的乘数。 |
| 锁定位置 | 设置 | 位置的 X、Y、Z 分轴开关。 |
| 锁定旋转 | 设置 | 旋转的 X、Y、Z 分轴开关。 |
| 锁定缩放 | 设置 | 缩放的 X、Y、Z 分轴开关。 |
| 位置小数位数 | 设置 | 位置的舍入小数位数，0–6，默认 4。 |
| 旋转小数位数 | 设置 | 旋转的舍入小数位数，0–6，默认 4。 |
| 缩放小数位数 | 设置 | 缩放的舍入小数位数，0–6，默认 4。 |

在编辑器中，当对象是场景对象且 **启用** 开启时，组件会运行 `Update`。它解析 **目标**，然后应用偏移量：位置是目标的 `TransformPoint` 对 **位置偏移** 的计算结果，旋转是目标的旋转乘以欧拉 **旋转偏移**，缩放则是目标的有损缩放逐分量乘以 **缩放偏移**。每个结果都会舍入到对应的小数位数设置，并且仅写入已开启锁定的轴、且仅当数值确实发生变化时写入。旋转比较使用角度容差，以免回绕后的欧拉值每帧都将场景标记为已修改。

当 **锁定** 关闭时，组件会检测自上次应用以来对象是否被其他操作移动，并根据对象当前相对于目标的世界姿态重新计算偏移量。**锁定** 开启时，三个偏移字段在检视器中处于禁用状态，而锁定轴和小数位数滑块仍可编辑，因为它们不是偏移量。

按钮的行为如下：

- **激活** 首先查找 Bone Proxy（见下文），根据对象当前相对于目标的姿态重新计算偏移量，然后将 **启用** 和 **锁定** 都设为开启。如果没有可用的目标，则直接返回，不更改偏移量或开关。
- **归零** 将位置和旋转偏移归零，将缩放偏移设为 (1, 1, 1)，并将 **启用** 和 **锁定** 设为开启。

如果同一对象上存在 `ModularAvatarBoneProxy` 且它有目标，组件的更改钩子会将 Bone Proxy 的目标复制到 **目标**，并将 Bone Proxy 的附加模式设为 `AsChildKeepWorldPose`。此时检视器中会隐藏 **目标** 字段，改为显示一个信息框：*“检测到 Bone Proxy 组件。目标将跟随 Bone Proxy 的目标。”* 否则，**目标** 字段会使用该包的对象引用选择器显示。

底部会显示一条警告：*“'Transform Follower' 仅在编辑器中有效。要将位置绑定到虚拟形象的骨骼，请改用 'Bone Proxy'。”* 该组件没有构建步骤；它会从构建后的虚拟形象中移除，对象只保留编辑器最后赋予它的变换。

## MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** 会在构建虚拟形象时，将携带该组件的对象直接移动到虚拟形象根对象下。该组件没有可编辑字段。

![MAEX Move To Root 检视器](/modular-avatar-extensions/move-to-root.png)

检视器显示一个只读的 **新路径** 字段。它显示 `<avatar root name>/<object name>`；如果对象还带有 **MAEX New Name** 组件且其 **新名称** 非空，则改为显示该新名称。只要检视器处于打开状态，该路径就会定期刷新。

构建步骤在 **Resolving** 阶段运行，位于 `MoveToRootPass` 中，在 New Name 步骤之后并在 NDMF 的 `AnimatorServicesContext` 内执行。该步骤会查找虚拟形象中的每个 **Move To Root** 组件，包括未激活对象上的组件。对于每个组件：

- 如果对象的父级已经是虚拟形象根对象，则不做任何操作。
- 否则，该步骤会用 `ObjectPathRemapper` 记录对象当前的虚拟路径，使以该对象为目标的动画剪辑继续跟随它，然后将对象重新设父级为虚拟形象根对象。对象保持其世界位置不变。

该组件本身会在 PlatformFinish 时移除。对应的 **Move To Root Of Reference** 组件由同一步骤处理（见下文）。

## MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** 会在构建期间将 **目标** 引用指定的对象直接移动到虚拟形象根对象下。该组件可以放在虚拟形象中的任意位置；移动的是被引用的对象。

![MAEX Move To Root Of Reference 检视器](/modular-avatar-extensions/move-to-root-of-reference.png)

检视器显示一个 **引用** 分区，其中包含：

- **目标**：应当将其父级移动到虚拟形象根对象的对象，以 AvatarObjectReference 路径存储。
- **新路径**：`<avatar root name>/<target name>` 的只读预览（未解析到目标时显示 `None`）。
- 一个帮助框：尚未设置目标时显示 *“选择要移动到虚拟形象根对象的对象。”*，设置目标路径后显示 *“此对象将被移动到虚拟形象根对象：'{0}'”*，其中显示引用路径。

构建步骤是 **Resolving** 阶段中 `MoveToRootPass` 的一部分，位于 New Name 之后并在 `AnimatorServicesContext` 内执行。对于虚拟形象中的每个 Move To Root Of Reference 组件（包括未激活的组件）：

- 引用路径为空或缺失时，报告 **无效引用路径**（Invalid Reference Path）错误并跳过该组件。
- 使用 `AvatarRootTransform.Find` 从虚拟形象根对象查找该路径。如果找不到任何对象，则报告 **未找到引用路径**（Reference Path Not Found）错误（“Can't find anything at path '{0}'.”）并跳过该组件。
- 否则，为动画路径重映射器记录被引用对象当前的虚拟路径，然后将该对象重新设父级为虚拟形象根对象。

与 Move To Root 一样，该组件会在 PlatformFinish 时从构建后的虚拟形象中移除。它的引用会根据记录的路径解析，因此请让引用始终指向虚拟形象内部的对象。

## MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** 会在虚拟形象构建期间重命名对象，同时让动画剪辑继续指向重命名后的对象。

![MAEX New Name 检视器](/modular-avatar-extensions/new-name.png)

检视器包含一个 **设置** 分区，其中有：

- **新名称**：要赋予对象的名称（`newName`）。其工具提示为 *“此对象的新名称”*。如果该字段留空，在编辑器中验证组件时会用对象当前的名称填充它。
- **在检视器中更改**：一个名为 **在检视器中更改** 的开关（`changeOnInspector`），工具提示为 *“在检视器中更改名称”*。开启时，在编辑器中更改 **新名称** 也会立即重命名场景对象，并记录为可撤销操作（“Change Object Name”），同时将对象和组件标记为已修改。关闭时，名称只在构建期间更改。

字段下方是一行预览，由两个禁用的对象字段组成：当前对象、一个箭头，以及第二个字段，其标签为 **新名称** 的值。

构建步骤是 **Resolving** 阶段中的 `NewNamePass`，在 `MoveToRootPass` 之前并在 `AnimatorServicesContext` 内执行。它会查找虚拟形象中的每个 New Name 组件，包括未激活对象上的组件。**新名称** 为空的组件会报告 *“尚未设置新名称。”* 并被跳过。对于其他组件，该步骤会先用 `ObjectPathRemapper` 记录对象当前的虚拟路径，然后再赋予新名称。先记录路径可以让动画剪辑在重命名后继续跟随对象，而不是继续指向旧路径。该组件在 PlatformFinish 时移除。

## MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** 会在编辑器中以及构建期间将对象放置在虚拟形象的视角位置。它需要 VRChat SDK 基础包（`MAEX_VRCSDK3_BASE`）；未安装该 SDK 时，组件不会存在。

![MAEX View Position 检视器](/modular-avatar-extensions/view-position.png)

当未分配虚拟形象描述符时，检视器顶部会显示一个错误帮助框：*“请为虚拟形象根对象添加虚拟形象描述符。”* 该组件会在编辑器中验证时自行从本对象上方的虚拟形象根对象查找虚拟形象描述符；无需填写描述符字段。其下方是一个 **设置** 分区，包含 **锁定**——一个分轴 X/Y/Z 开关，用于决定哪些世界位置轴跟随视角位置（默认全部开启）。底部信息框显示 *“此对象将跟随视角位置。”*

在编辑器中，`Update` 会在编辑模式下对场景对象运行（不在播放模式下运行）。如果找到虚拟形象描述符，它会计算虚拟形象描述符的 `ViewPosition` 的世界坐标，并将对象的世界位置在 **锁定** 位开启的轴上移动到该点，仅在数值不同时写入变换。

构建步骤是 **Generating** 阶段中的 `ViewPositionPass`，仅对 VRChat Avatar 3.0 构建（`VRChatAvatar30`）启用，并且仅在存在 VRChat SDK 基础包时编译。如果虚拟形象存在任何 View Position 组件但虚拟形象根对象上没有 `VRC_AvatarDescriptor`，则报告 **未找到虚拟形象描述符**（Avatar Descriptor Not Found）错误并停止。否则，它会计算描述符的视角位置，并将每个 View Position 组件的变换的世界位置设为该点。分轴 **锁定** 只影响编辑器预览：构建时会写入完整的世界位置。该组件在 PlatformFinish 时移除。

## MAEX World Scale

**Add Component &gt; Modular Avatar EX &gt; MAEX World Scale** 会让对象保持单位世界缩放，从而抵消父级缩放的影响。在编辑器中，它会更新局部缩放以跟随 (1, 1, 1) 的世界缩放；在构建期间，它会添加一个缩放约束，其来源是该包内置的世界参考预制体。

![MAEX World Scale 检视器](/modular-avatar-extensions/world-scale.png)

检视器包含一个 **设置** 分区，其中有一个开关：

- **仅编辑器**：开启时，构建步骤会跳过该组件，仅在编辑器中应用预览。关闭时（默认），构建会添加运行时约束。

下方的信息框显示 *“此对象的缩放跟随世界缩放。”*

在编辑器中，无论 **仅编辑器** 是否开启，`Update` 都会在编辑模式下对场景对象运行（不在播放模式下运行）。它计算使对象的世界有损缩放等于 (1, 1, 1) 的局部缩放，舍入到两位小数，并在数值不同时写入。该局部缩放是父级有损缩放的倒数，或者在对象没有父级时为 (1, 1, 1)。由于不会补偿非均匀缩放父级带来的旋转和切变，因此结果仅对均匀缩放的父级精确成立。

构建步骤是 **Generating** 阶段中的 `WorldScalePass`。它收集虚拟形象中所有 **仅编辑器** 关闭的 World Scale 组件。它通过 GUID 加载内置的 `World.prefab`（一个位于原点、具有单位变换且名为 `World` 的对象），如果缺少该资源则报告 **未找到世界预制体**（World Prefab Not Found）。对于每个剩余组件，它会为对象添加一个缩放约束：

| 构建环境 | 添加的组件 | 来源与设置 |
| --- | --- | --- |
| 存在 VRChat SDK 基础包（`MAEX_VRCSDK3_BASE`） | `VRCScaleConstraint` | 来源为 `World` 预制体变换，权重 1；开启 Locked 和 IsActive。 |
| 没有 VRChat SDK 基础包 | Unity `ScaleConstraint` | 来源变换为 `World` 预制体变换，权重 1；开启 locked 和启用约束。 |

两种情况下，对象的世界缩放都会跟随参考世界预制体的单位缩放。启用 **仅编辑器** 时，不会添加约束，组件会在 PlatformFinish 时移除，只保留编辑器预览写入的局部缩放。组件本身会从构建后的虚拟形象中移除。

## MAEX Layer Index Control

**Layer Index Control** 是一个 Animator 状态机行为，而不是 GameObject 组件：请通过 Animator 层状态机上的 **Add Behaviour** 菜单添加，而不是通过 **Add Component**。它会在虚拟形象构建所处理的控制器中将该层移动到选定的索引。它的类是一个 `StateMachineBehaviour`，因此由对应的构建步骤消耗并移除，而不是由 PlatformFinish 的组件清理逻辑移除。

![MAEX Layer Index Control 检视器](/modular-avatar-extensions/layer-index-control.png)

检视器（当选中某层的该行为时，也会嵌入 Unity 的 Animator 状态机检视器中）包含：

| 控件 | 用途 |
| --- | --- |
| 移到顶部 | 将 **图层索引** 设为 0。 |
| 上移 | 递减 **图层索引**，最小到 0。 |
| 下移 | 递增 **图层索引**。 |
| 图层索引 | 构建期间将该层移动到的目标图层索引（0 为最顶层）。 |

三个按钮都会记录撤销，并应用于所有选中的控件。信息框显示 *“构建期间，此行为所附加的动画层会被移动到选定的图层索引。”* 下方的提示显示 *“请将此行为附加到层的状态机。索引 0 是最顶层；超出图层数量范围的索引会被限制到最近的有效索引。”*

构建步骤是 `LayerIndexControlPass`，它在 **Optimizing** 阶段运行，位于 **Modular Avatar 之后**。它仅在 VRChat 虚拟形象下编译并启用（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`），并使用 `AnimatorServicesContext`。对于 Modular Avatar 构建的每个不同控制器：

- 它会扫描每个层的状态机以查找 `ModularAvatarExtensionsLayerIndexControl` 行为。如果某一层有多个，则记录一条非致命的 **多个图层索引控件**（Multiple Layer Index Controls）消息，并只使用第一个。
- 请求的索引会被限制到控制器的有效图层范围内。如果两个受控层请求同一个目标索引，则后一个会被跳过并记录一条非致命的 **重复图层索引**（Duplicate Layer Index）消息。
- 受控层会被放置到请求的索引位置。所有未受控层按原始相对顺序填充剩余位置。
- 最后，所有 Layer Index Control 行为都会从各层的状态机中移除并销毁，不会留在构建后的控制器中。

## MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** 会修正 Modular Avatar 的 MMD 层的顺序，并写入以用户命名的参数，用于报告虚拟形象是否处于 MMD 世界中。它仅在 Modular Avatar 为虚拟形象创建 MMD 层时生效。

![MAEX MMD Layer Fix 检视器](/modular-avatar-extensions/mmd-layer-fix.png)

检视器包含两个分区和一条提示：

- **行为**：一个信息框，内容为 *“构建期间，Modular Avatar MMD Control 层和 Merge Blend Tree 层会被移动到图层索引 2 和 3。缺失的层会用占位层填补，以保持索引稳定。”*
- **MMD 参数**：一个可重新排序的参数条目列表，底部带有添加/移除按钮。每行包含一个名称字段和一个类型字段，可选择 Float、Int 或 Bool。该列表支持该包的右键菜单（移除、复制、上移、下移）。其信息框显示 *“未处于 MMD 世界时每个参数为 1，处于 MMD 世界时为 0。无论其类型设置为何，都会以浮点数添加到 FX 控制器中，因为该状态是以浮点曲线写入的。”*
- 分区下方的提示显示 *“仅当 Modular Avatar 为此虚拟形象创建 MMD 层时生效。”*

构建步骤是 `MmdLayerFixPass`，它在 **Optimizing** 阶段运行，位于 **Modular Avatar 之后**，仅在 VRChat 虚拟形象下编译并启用（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`），并使用 `AnimatorServicesContext`。

该步骤收集虚拟形象中的每个 MMD Layer Fix 组件，包括未激活对象上的组件。如果不存在则直接返回。然后它会读取构建后的 FX 控制器，并在其图层中查找：

- `Modular Avatar: MMD Control`（Modular Avatar 的 MMD 控制层，其动画剪辑用于检测 MMD 世界）。
- `ModularAvatar: Merge Blend Tree`（Modular Avatar 的合并混合树层）。

如果没有 FX 控制器，或者两个层都未找到，则报告一条非致命的 **未找到 MMD 层**（MMD Layers Not Found）错误并返回。否则：

- **参数**：合并虚拟形象中所有 MMD Layer Fix 组件的全部参数条目；忽略空名称，跨组件重复的名称只写入一次。当 MMD Control 层存在时，每个已命名参数都会在 FX 控制器中设为 **Float**，默认值为 0（即使对应行的类型是 Int 或 Bool，即使控制器中已存在该参数），并在 MMD Control 层的检测动画剪辑中添加一条值为 1 的常量浮点曲线。因此，当控制层运行时该参数读数为 1，而在 MMD 世界中 Modular Avatar 的该层被关闭时回退为 0。如果 MMD Control 层没有动画剪辑，则记录非致命的 **未找到 MMD 检测剪辑**（MMD Detection Clip Not Found）错误，并且不写入任何参数。如果列出了参数但缺少 MMD Control 层，则记录非致命的 **未找到 MMD 控制层**（MMD Control Layer Not Found）错误。
- **图层顺序**：当 MMD Control 层当前位于索引 2 之下（索引大于 2）时，将其移动到图层索引 2；当 Merge Blend Tree 层当前位于索引 3 之上时，将其移动到索引 3。如果需要填补空隙才能到达这些索引，该步骤会插入名为 `Modular Avatar EX: MMD Dummy` 的占位层，并带上各自的占位 Bool 参数，以保持固定索引稳定。已经处于正确顺序的层保持原位。

组件本身会在 PlatformFinish 时从构建后的虚拟形象中移除。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [响应式对象](./Reactive-Objects.md)
- [动态](./Dynamics.md)
