# 安装

可以用 ALCOM、VPM CLI，或把仓库添加到项目中来安装 `io.github.ykysnk.yky-toolkit`。该包依赖 `io.github.ykysnk.utils` 和
`io.github.ykysnk.localization`，VPM 会一并安装。

## 安装之后

各窗口会出现在 **Tools &gt; YKYToolkit** 下：

- UPM Installer
- Import Watcher 与 Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Performance Diagnostics
- Script Browser
- Folder Icon
- Preferences
- Clear Shader Cache、Force Clear Temp Files、Clear Empty Folder、Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

右键操作会添加到 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit** 以及组件菜单中，**Assets &gt; Create &gt; YKYToolkit** 还会添加 Texture Container 和 Mask Texture Container 资源。参见 [文件夹图标](./Folder-Icons.md)、[贴图容器](./Texture-Containers.md) 和 [Animator 参数曲线](./Animator-Parameter-Curves.md)。

## 可选：lilEditorToolbox

`jp.lilxyzw.editortoolbox` 仅在导入 `.unitypackage` 文件时为可选项：安装后，工具包会通过它导入 `.unitypackage` 文件，否则回退到 Unity 自带的导入器。VRChat 组件图标和[组件图标](./Preferences.md)映射无需它即可使用。
