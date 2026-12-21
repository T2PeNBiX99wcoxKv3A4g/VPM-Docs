# 安装

可以用 ALCOM、VPM CLI，或把仓库添加到项目中来安装 `io.github.ykysnk.yky-toolkit`。该包依赖 `io.github.ykysnk.utils` 和
`io.github.ykysnk.localization`，VPM 会一并安装。

## 安装之后

各窗口会出现在 **Tools &gt; YKYToolkit** 下：

- UPM Installer
- Package Security Rules
- Import Watcher 与 Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Performance Diagnostics
- Script Browser
- Avatar Batch Uploader（需要 VRChat Avatars SDK）
- Folder Icon
- Preferences
- Clear Shader Cache、Force Clear Temp Files、Clear Empty Folder、Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

导入 `.unitypackage` 时还会打开工具包的[包导入窗口](./Package-Import.md)而不是 Unity 的 Import Unity Package 对话框；它包含预览以及由[包安全规则](./Package-Security-Rules.md)驱动的静态安全检查。可在[首选项](./Preferences.md)中关闭 **使用 YKY Toolkit 包导入窗口** 以恢复 Unity 的对话框。

右键操作会添加到 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit** 以及组件菜单中，**Assets &gt; Create &gt; YKYToolkit** 还会添加 Texture Container 和 Mask Texture Container 资源。参见 [文件夹图标](./Folder-Icons.md)、[贴图容器](./Texture-Containers.md) 和 [Animator 参数曲线](./Animator-Parameter-Curves.md)。

[虚拟形象批量上传器](./Avatar-Batch-Uploader.md) 仅在安装了 VRChat Avatars SDK（`com.vrchat.avatars`）时可用；工具包本身不依赖它，没有它也能正常使用。

## 可选：lilEditorToolbox

`jp.lilxyzw.editortoolbox` 是可选的。工具包的[包导入窗口](./Package-Import.md)、VRChat 组件图标以及[组件图标](./Preferences.md)映射无需它即可使用；包导入替换可在[首选项](./Preferences.md)中切换。
