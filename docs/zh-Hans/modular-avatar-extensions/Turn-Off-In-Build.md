# Turn Off In Build

**MAEX Turn Off In Build** 会在虚拟形象构建期间停用其 GameObject。它是 **Turn On In Build** 的反向操作。

通过 **Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** 添加。

![MAEX Turn Off In Build 检视器](/modular-avatar-extensions/turn-off-in-build.png)

在 **设置** 下它具有相同的字段：**Is Early**（默认关闭）和 **预览**（默认开启）。信息框显示：*此对象将在虚拟形象构建过程中禁用。*

**编辑器行为**

当对象或其任意祖先通过开启了 **预览** 的组件关闭时，**Turn On or Off** 预览会隐藏渲染器。与 **Turn On In Build** 一样，同一对象上的 **Turn On In Build** 优先于该组件，而开启子对象不会覆盖未激活的父对象。

**构建行为**

它使用与 **Turn On In Build** 相同的两个步骤。**Is Early** 开启时，对象在 **Generating** 阶段、Modular Avatar 之前被停用；关闭时，对象在 **Transforming** 阶段、Modular Avatar 之后被停用。两种情况下搜索都会包含未激活对象。

## 另请参阅

- [概览](./Overview.md)
- [安装](./Installation.md)
- [约束禁用器](./Constraint-Disabler.md)
