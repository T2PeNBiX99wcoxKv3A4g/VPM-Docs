# Animator 参数曲线

**Animator 参数曲线** 用于编辑存储在 `AnimationClip` 中的根 Animator 参数曲线。Unity 的 Animation 窗口官方只公开 Float 参数，因此这个窗口让添加和编辑这些曲线变得直接。

可以从以下位置打开：

- **Tools &gt; YKYToolkit &gt; Animator Parameter Curves**
- Animation 窗口选项卡的右键菜单：**YKY Toolkit &gt; Animator Parameter Curves...**
- **Assets &gt; YKYToolkit &gt; Edit Animator Parameter Curves...**

![Animator 参数曲线窗口](/yky-toolkit/animator-parameter-curves.png)

## 编辑曲线与关键帧

- 选择 **动画剪辑** 和 **Animator Controller**。曲线会写入根级的 `Animator` 组件；Float 参数是官方受支持的类型。
- **现有的 Animator 参数曲线** 会列出每个参数及其全部关键帧。点击某一行可选中该参数；× 按钮会移除曲线。
- 所选参数名称显示在编辑卡片的顶部，其下是控制器参数选择器和名称字段，并带有 Float/非 Float 提示。
- 添加关键帧前先设置 **帧**、**值** 和 **阶梯关键帧（常量）**；**添加/更新关键帧** 会在该帧写入关键帧。**应用到整个片段** 会把整个片段设为该值。
- **&lt;Parameter&gt; 的关键帧** 会列出每个关键帧及其帧/时间，以及可编辑的 **值** 字段。修改值后按 Enter 或离开字段即可更新曲线；× 按钮会移除该关键帧。
- 窗口打开期间会自动刷新：每 0.2 秒轮询一次，再加上 Undo/Redo、项目变更和焦点事件，使在其他位置编辑曲线、关键帧和控制器参数时保持同步。
