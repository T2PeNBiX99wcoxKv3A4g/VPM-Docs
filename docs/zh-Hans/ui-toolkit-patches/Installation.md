# 安装

该包名为 `io.github.ykysnk.ui-toolkit-patches`，通过仓库 [https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/](https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/) 分发。

将仓库添加到 ALCOM 或 VPM CLI，然后安装 **UI Toolkit Patches**。它的 VPM 依赖 `io.github.ykysnk.utils` 和 `io.github.ykysnk.localization` 会自动安装。需要 Unity 2022.3 或更高版本。

## 安装之后

该包会自动启用，不会添加需要打开的菜单项。在使用被补丁替换的 Unity 编辑器时，其 UI Toolkit 视图会相应出现：

- 选中单个 `AnimatorStateMachine`（例如 Animator Controller 中的层或子状态机）即可看到 [Animator 状态机检视器](./Animator-State-Machine-Inspector.md)。
- 从检视器打开某个预制体实例的覆盖项即可看到 [预制体覆盖窗口](./Prefab-Overrides-Window.md)，选中一行会打开 [预制体比较](./Prefab-Comparison.md) 弹出窗口。
- 在 Windows 上打开 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 上打开 **Unity &gt; Preferences &gt; UI Toolkit Patches**，以更改[首选项](./Preferences.md)。

两项覆盖默认均处于启用状态。若要让某项功能回到 Unity 原生的 IMGUI 编辑器，请在[首选项](./Preferences.md)中关闭对应开关。

## 更新

像往常一样通过 VPM 客户端更新该包。已安装的视图会跟随 VPM 选择的版本；该包不会创建项目资源。
