# Turn On In Build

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

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
