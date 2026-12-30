# 安装

包名为 `io.github.ykysnk.ui-toolkit-patches`，通过位于 <https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/> 的仓库发布。

将该仓库添加到 ALCOM 或 VPM CLI，然后安装 **UI Toolkit Patches**。其 VPM 依赖 `io.github.ykysnk.utils` 与 `io.github.ykysnk.localization` 会自动安装。需要 Unity 2022.3 或更新版本。

## 安装之后

包会自动启用，不会添加需要打开的菜单项。使用已修补的 Unity 编辑器时，其 UI Toolkit 视图会出现：

- 选择 `AnimatorStateMachine` 以查看 [Animator 状态机检查器](./Animator-State-Machine-Inspector.md)。
- 打开 Prefab 实例的覆盖以查看 [Prefab 覆盖窗口](./Prefab-Overrides-Window.md)与 [Prefab 比较](./Prefab-Comparison.md)。
- 在[首选项](./Preferences.md)开启 **重写 Project 浏览器（试验）** 以使用 [Project 浏览器](./Project-Browser.md)。
- 在首选项开启 **重写 Console 窗口** 以使用 [Console 窗口](./Console-Window.md)。
- 开启 **Use UI Toolkit Context Menus** 或 **Override Native Unity Dialogs** 以使用[上下文菜单与对话框](./Context-Menus.md)。
- 在 Windows 打开 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 打开 **Unity &gt; Preferences &gt; UI Toolkit Patches** 以更改所有[首选项](./Preferences.md)。

Animator 与 Prefab 覆盖默认开启；Project 浏览器、Console、上下文菜单与对话框替换默认关闭。

## 更新

照常通过 VPM 客户端更新包。已安装的视图跟随 VPM 选择的版本；包不会创建项目资源。
