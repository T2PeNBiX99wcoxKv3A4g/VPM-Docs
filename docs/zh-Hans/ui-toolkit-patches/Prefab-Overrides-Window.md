# 预制体覆盖窗口

预制体覆盖弹出窗口使用 UI Toolkit 绘制，而覆盖树、选择与操作仍由 Unity 的预制体覆盖窗口负责。

![预制体覆盖窗口](/ui-toolkit-patches/prefab-overrides-window.png)

## 标题栏

标题栏显示覆盖标题、这些覆盖所属的预制体实例，以及场景或预制体上下文。当无法对该实例应用覆盖时，标题会变为 **Review or Revert Overrides**，并且 Apply 按钮会被禁用。

## 覆盖树

该树列出选中的预制体实例、其中发生更改的对象和组件，以及嵌套覆盖：

- 图标和叠加图标用于区分对象、已移除和已添加的组件。
- 选中单条覆盖行时，会在该行旁边打开 [预制体比较](./Prefab-Comparison.md) 弹出窗口。
- 选中多行时，操作按钮会切换为 **Revert Selected** 和 **Apply Selected**。
- 窗口在执行操作后刷新时，会恢复折叠的节点和选中状态。

## 操作与状态

- **Revert All** 还原实例上的所有覆盖；**Apply All** 将适用的覆盖应用到源预制体。
- **Revert Selected** 和 **Apply Selected** 作用于选中的覆盖。
- **Unused overrides** 打开 Unity 的未使用覆盖弹出窗口；移除未使用的覆盖后会刷新该树。
- 没有可显示的内容时，窗口会显示 **No overrides**、针对选中多个预制体的提示消息，或 Unity 针对无效脚本、缺失的 SerializeReference 类型、模型预制体和不可变预制体显示的警告帮助框。
- 当弹出窗口获得焦点时，按 **Escape** 可将其关闭。

## 回退

如果构建视图时发生异常，则使用原生 IMGUI 预制体覆盖窗口。在[首选项](./Preferences.md)中关闭 **覆盖预制体覆盖窗口** 会同时将此窗口和比较弹出窗口恢复为 Unity 的原生实现。
