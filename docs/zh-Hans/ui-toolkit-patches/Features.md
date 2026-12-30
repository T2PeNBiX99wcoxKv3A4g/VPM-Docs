# 功能列表

本页列出 UI Toolkit Patches 替换的主要视图及各视图可用操作。详细信息、选项与截图请参见各链接页面。

## Animator 状态机检查器

入口：在 Animator 窗口选择单个 `AnimatorStateMachine`（例如图层或子状态机）。参见 [Animator 状态机检查器](./Animator-State-Machine-Inspector.md)。

- 带折叠区、图标、记住展开状态的 UI Toolkit 行为列表，以及 **?**、预设与 **⋮** 标题栏按钮。
- **Add Behaviour** 按钮使用 Unity 原生行为选择器。
- UI Toolkit 组件内容（`CreateInspectorGUI()` 或 `IEmbeddedInspector`），以及 `IMGUIContainer` 中的 IMGUI 回退。
- 有转换编辑器时显示在顶部。
- 行为上下文菜单操作：Edit Script、Reset、Save changes in PlayMode、Remove、Move Up、Move Down、Copy、Paste Behaviour As New 与 Paste Behaviour Values。
- 行为变化或编辑器失效时刷新；出错时自动回退到原生检查器。

## Prefab 覆盖窗口与 Prefab 比较

入口：打开 Prefab 实例的 Overrides 菜单，再选择一行以打开比较。参见 [Prefab 覆盖窗口](./Prefab-Overrides-Window.md)与 [Prefab 比较](./Prefab-Comparison.md)。

- 包含 Prefab 实例与上下文、警告框及未使用覆盖按钮的标题栏。
- 带图标、多选与保留展开／选中行的覆盖树。
- Revert All、Apply All、Revert Selected 与 Apply Selected。
- 比较弹窗含 Prefab Source 与 Override 列、Revert 与 Apply 下拉菜单、UI Toolkit 或 IMGUI 组件内容，以及保留的属性上下文菜单。
- Escape 关闭弹窗；点击单行打开比较，多选或无选择时隐藏。

## Project 浏览器

入口：在[首选项](./Preferences.md)启用 **重写 Project 浏览器（试验）**。参见 [Project 浏览器](./Project-Browser.md)。

- 含 Favorites、Tags、Assets 与 Packages 的文件夹树，以及路径导航。
- 搜索范围、类型／标签／日志筛选、保存搜索与隐藏包切换。
- 列表／树形与网格视图，支持独立图标大小、子资源、异步预览与 **Ctrl + 鼠标滚轮**缩放。
- Asset Markers、Project Tags、文件夹内容叠加、自定义图标叠加、Prefab／材质徽章、层级线与 Unitypackage 高亮。
- 就地重命名、Create 菜单、拖放移动／复制／导入、原生上下文菜单、键盘快捷键与扩展回调。

## Console 窗口

入口：在[首选项](./Preferences.md)启用 **重写 Console 窗口**。参见 [Console 窗口](./Console-Window.md)。

- 工具栏含 Clear 下拉菜单、Collapse、Error Pause、Editor／Player 下拉菜单、Settings 菜单、搜索与严重程度计数。
- 日志列表含严重程度图标、合并重复数量气泡、时间戳、可配置行数限制，并按最后发生时间排序。
- 可调整大小的详情面板含 Copy Log、Open Source、自动换行、可复制文字与可点击文件链接。
- 上下文菜单、键盘选择／快捷键、堆栈裁剪模式（None、Strip、Move hidden frames to end）与字体大小设置。

## 上下文菜单与对话框

入口：在[首选项](./Preferences.md)开启 **Use UI Toolkit Context Menus** 或 **Override Native Unity Dialogs**。参见 [上下文菜单与对话框](./Context-Menus.md)。

- 使用 UI Toolkit 替换 `GenericMenu`、菜单路径弹出菜单与自定义菜单，支持子菜单、分隔线、快捷键、勾选／禁用状态与开关动画。
- 使用 UI Toolkit 阻塞式对话框替换 `EditorUtility.DisplayDialog` 与 `DisplayDialogComplex`。
- 原生对象上下文菜单与主菜单栏不会被替换。

## 首选项与编辑器工具

入口：Windows 的 **Edit &gt; Preferences &gt; UI Toolkit Patches** 或 macOS 的 **Unity &gt; Preferences &gt; UI Toolkit Patches**。参见[首选项](./Preferences.md)。

- Animator、Prefab 覆盖、原生对话框与上下文菜单的界面覆盖开关。
- Project 浏览器与 Console 区域及其重写与选项。
- 项目与搜索工具：加速对象选择器、Asset Previewer 重绘修复、Unity Search 索引与文件夹分数修复。
- 内存与自动清理：自动／手动未使用资源清理、清理间隔、内存压力阈值与 Windows 工作集裁剪。
- 编辑器性能：Modular Avatar 骨架锁定与 NDMF 属性监视器节流、编辑器更新频率限制、Asset Import Worker 数量、lilEditorToolbox 多边形计数器与 Mochie Shader Upgrader 优化。
