# 概览

YKY Toolkit 是一组面向日常 Unity 工作的编辑器窗口与右键菜单操作：安装包、监视导入、监控内存、清理缓存以及编辑 Transform。

所有功能都位于 **Tools &gt; YKYToolkit** 下，右键操作位于 **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit**
以及组件的右键菜单中。[功能列表](./Features.md) 把它们集中列在一起。

## 包含的内容

| 窗口                                         | 功能                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------|
| [UPM 安装器](./UPM-Installer.md)             | 安装、删除和更新 UPM 包，并维护可复用的包列表。                            |
| [包导入窗口](./Package-Import.md)           | 用带预览和静态安全检查的窗口替换 Unity 的 Import Unity Package 对话框。    |
| [包安全规则](./Package-Security-Rules.md)   | 导入安全检查背后的 JSON 规则，支持项目规则和全局远程链接。                |
| [导入监视器](./Import-Watcher.md)            | 记录导入了什么、何时导入、来自何处，并按扩展名高亮新资源。                 |
| [文件夹图标](./Folder-Icons.md)              | 为每个文件夹指定存储在文件夹内的 `FolderIcon.asset` 与贴图图标。           |
| [贴图容器](./Texture-Containers.md)          | 从合成图层或打包的遮罩通道生成 `Texture2D` 资源。                          |
| [Animator 参数曲线](./Animator-Parameter-Curves.md) | 直接编辑根 Animator 参数曲线、关键帧和数值。                        |
| [事件泄漏检测器](./Event-Leak-Detector.md) | 查找缺失、失效、不匹配和重复的 UnityEvent 持久监听器。             |
| [性能诊断](./Performance-Diagnostics.md)     | 编辑器实时指标、主线程停顿监视，以及场景和项目资源扫描。                   |
| [脚本浏览器](./Script-Browser.md)            | 可浏览、可搜索的 Assets 与 Packages C# 脚本视图。                         |
| [虚拟形象批量上传器](./Avatar-Batch-Uploader.md) | 保存虚拟形象上传元数据，为放置在场景中的虚拟形象建立索引，并批量上传到 Windows、Android 和 iOS。 |
| 删除历史                                     | 列出本次会话中被删除以及被重新创建的资源。                                 |
| Unity 资源监视器                             | 编辑器进程的实时内存与 CPU 计数。                                          |
| [工具](./Tools.md)                           | 缓存清理、资源备份、GUID 复制、约束转换以及组件复制/粘贴。                 |
| [Transform 检视器](./Transform-Inspector.md) | 支持表达式、对齐、剪贴板和锁定的增强版 Transform 检视器。                  |
| Transform 表达式                             | 表达式语法的速查表，支持搜索与复制示例。                                   |
| [首选项](./Preferences.md)                   | 语言、主题色、删除保护、包导入开关、规则入口以及各历史记录的上限。         |

窗口文字会随语言变化；语言选择器是 [首选项](./Preferences.md) 页面的第一张卡片。

## 依赖

| 包                              | 原因                                    |
|---------------------------------|-----------------------------------------|
| `io.github.ykysnk.utils`        | 检视器基类、GUI 辅助工具和 UPM 客户端。 |
| `io.github.ykysnk.localization` | 编辑器文案；各窗口均已翻译。            |

两者都是 VPM 依赖，会被自动解析。VRChat Avatars SDK（`com.vrchat.avatars`）是可选的，只有[虚拟形象批量上传器](./Avatar-Batch-Uploader.md)需要它，不会自动安装。`jp.lilxyzw.editortoolbox` 是可选的，导入 `.unitypackage` 并不需要它：工具包会用自带的[包导入窗口](./Package-Import.md)替换 Unity 的 Import Unity Package 对话框，可在[首选项](./Preferences.md)中关闭该替换以恢复 Unity 的对话框。由 lilxyzw 提供的 CC0 VRChat 组件图标已随工具包附带，因此图标替换和[组件图标](./Preferences.md)映射无需它即可使用。
