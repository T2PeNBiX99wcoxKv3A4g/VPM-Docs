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
- Folder Icon
- Preferences
- Clear Shader Cache、Force Clear Temp Files、Clear Empty Folder、Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

右键操作会添加到 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit** 以及组件菜单中，**Assets &gt; Create &gt; YKYToolkit** 还会添加 Texture Container 和 Mask Texture Container 资源。参见 [文件夹图标](./Folder-Icons.md)、[贴图容器](./Texture-Containers.md) 和 [Animator 参数曲线](./Animator-Parameter-Curves.md)。

## 可选：lilEditorToolbox

安装 `jp.lilxyzw.editortoolbox` 后，工具包会通过它导入 `.unitypackage` 文件，首选项中的常规开关可用其附带的 CC0 VRChat 图标替换 Inspector 组件图标。未安装时，工具包会回退到 Unity 自带的导入器，该开关会隐藏，但组件图标映射列表仍可使用。
