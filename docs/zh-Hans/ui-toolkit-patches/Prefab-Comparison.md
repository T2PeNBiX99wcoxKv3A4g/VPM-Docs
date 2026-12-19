# 预制体比较

在[预制体覆盖窗口](./Prefab-Overrides-Window.md)中选中单条覆盖，就会打开比较弹出窗口。它使用 UI Toolkit 并排显示预制体源和覆盖一侧，并保留 Unity 原生的属性编辑器、右键菜单和应用目标。

![预制体比较弹出窗口](/ui-toolkit-patches/prefab-comparison.png)

## 标题栏与操作

- 左栏是 **Prefab Source**，为只读；右栏是 **Override**，可以编辑。
- 对于已添加或已移除的对象，则改为显示单一的 **Added** 或 **Removed** 栏。
- **Revert** 还原当前覆盖并关闭弹出窗口。
- **Apply** 打开一个 UI Toolkit 下拉菜单，其中包含与 Unity 原生菜单相同的应用目标；当覆盖无法应用时，**Apply** 会被禁用。
- 当所选修改已不存在时，会显示 **No Overrides**。

## 组件编辑器

每一侧都会自动选择其组件视图：

- 提供 UI Toolkit 检视器的编辑器（`CreateInspectorGUI()` 或该包的 `IEmbeddedInspector`）会以 UI Toolkit 渲染在带有组件图标和标题的折叠区中。
- GameObject 和仅支持 IMGUI 的编辑器（包括 `GenericInspector`）会被托管在 `IMGUIContainer` 中，并设置 Unity 的比较模式和禁用状态。

![IMGUI 组件比较](/ui-toolkit-patches/prefab-comparison-imgui.png)

两种路径都会保留 Unity 原生的属性右键菜单，例如 **Copy Property Path**、**Apply to Prefab**、**Revert**、**Copy** 和 **Paste**，而在 **Override** 一侧所做的编辑会把所属窗口标记为需要刷新。

## 高度与滚动

弹出窗口的高度会跟随测量出的内容高度，上限为 `min(contentHeight, clamp(screenHeight - 160, 240, 800))` 点。超出可见弹出窗口高度的内容会放入垂直 `ScrollView`，因此较长的组件检视器仍然可用，且标题栏保持可见。主体会等待 IMGUI 编辑器完成测量后再调整弹出窗口大小，从而避免弹出窗口打开时闪现过高的面板。

## 回退

如果无法构建比较视图，则会显示 Unity 原生的比较弹出窗口。在[首选项](./Preferences.md)中关闭 **覆盖预制体覆盖窗口** 会恢复原生窗口和比较弹出窗口。
