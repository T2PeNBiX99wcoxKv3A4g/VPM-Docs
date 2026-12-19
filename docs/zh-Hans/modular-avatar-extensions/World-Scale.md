# MAEX World Scale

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

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
