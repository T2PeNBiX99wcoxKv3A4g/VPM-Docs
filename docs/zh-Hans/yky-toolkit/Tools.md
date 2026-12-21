# 工具

一些否则需要翻好几层菜单才能用到的便捷操作。

## 维护

| 菜单                                                                                          | 作用                                                                                                          |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Tools &gt; YKYToolkit &gt; Clear Shader Cache                                                 | 删除 Unity 已编译的着色器缓存。                                                                               |
| Tools &gt; YKYToolkit &gt; Force Clear Temp Files                                             | 删除项目的 `Temp` 文件夹（Unity 会重新构建它）。                                                              |
| Tools &gt; YKYToolkit &gt; Clear Empty Folder                                                 | 从项目中移除空文件夹。                                                                                        |
| Tools &gt; YKYToolkit &gt; Allow Async Compilation                                            | 切换后台着色器编译；勾选状态表示当前是否启用。                                                                |
| Assets &gt; YKYToolkit &gt; Asset Backup                                                      | 把选中的资源复制到一个带时间戳的备份文件夹。                                                                  |
| Assets &gt; YKYToolkit &gt; Asset GUID Copy                                                   | 把选中资源的 GUID 复制到剪贴板。                                                                              |
| Assets &gt; YKYToolkit &gt; Delete Selected / GameObject &gt; YKYToolkit &gt; Delete Selected | 删除选中内容并记录到删除历史中；受保护的目录会被拒绝，而不会被删除。                                          |

## 对象

**Set Object and Tag**（位于 GameObject 和 Tools 菜单）用于在普通对象与仅在编辑器中可见的对象之间切换：处于激活状态的
对象会被停用并标记为 `EditorOnly`，同时记住它之前的标签和激活状态；再次对该对象执行该命令会同时恢复两者。

## 组件

| 菜单                                       | 作用                                 |
|--------------------------------------------|--------------------------------------|
| Copy All Components                        | 复制选中对象的所有组件。             |
| Paste All Components                       | 把它们粘贴到另一个对象上。           |
| Paste All Components With Transform        | 同上，并同时应用复制来的变换。       |
| Copy Transform Tree / Paste Transform Tree | 复制或粘贴包含变换和组件的整个层级。 |

复制的数据通过剪贴板传递，因此可以在场景和预制体之间移动。

## 约束

| 菜单                                       | 作用                                    |
|--------------------------------------------|-----------------------------------------|
| Convert Unity Constraint To VRC Constraint | 把 Unity 约束替换为 VRChat 的等效约束。 |
| Convert VRC Constraint To Unity Constraint | 反向转换，便于在 VRChat 之外做原型。    |

两个操作都可以撤销，并会保留约束设置。

## Unity 资源监视器

**Tools &gt; YKYToolkit &gt; Unity Resource Monitor** 实时显示编辑器进程的状态，每 100 毫秒刷新一次：CPU 占用、已用托管堆、
保留内存、已分配内存、图形内存、空闲的保留内存以及临时分配器。每个计数显示当前值，提示信息会说明它衡量的内容。
测试期间建议一直开着。

![Unity 资源监视器窗口](/yky-toolkit/resource-monitor.png)

## Discord Rich Presence

Discord SDK 的相关操作（**Initialize / Restart / Shutdown**）控制可选的编辑器 Rich Presence：编辑器状态会显示当前项目与场景。SDK
仅在编辑器中提供，永远不会进入构建；[首选项](./Preferences.md) 中的 **启用 Discord Rich Presence** 可以完全关闭该连接。

## 事件泄漏检测器

**Tools &gt; YKYToolkit &gt; Event Leak Detector** 会扫描已打开场景、选中资源和项目预制体中序列化的 `UnityEvent` 持久调用，查找目标缺失、方法缺失、签名不匹配、重复监听器和无法解析的目标类型。参见 [事件泄漏检测器](./Event-Leak-Detector.md)。

## 性能诊断

**Tools &gt; YKYToolkit &gt; Performance Diagnostics** 打开一个用于排查大型项目中编辑器卡顿原因的编辑器窗口。**概览** 选项卡显示实时指标和主线程停顿监视器；**场景复杂度** 与 **项目资源** 则按需扫描已打开的场景和项目，并显示可取消的进度条。参见 [性能诊断](./Performance-Diagnostics.md)。

## 脚本浏览器

**Tools &gt; YKYToolkit &gt; Script Browser** 分别扫描 `Assets/` 和 `Packages/` 下的 `.cs` 脚本，可在文件夹树中浏览、跨元数据与源代码搜索，并在脚本编辑器中打开脚本。参见 [脚本浏览器](./Script-Browser.md)。

## 虚拟形象批量上传器

**Tools &gt; YKYToolkit &gt; Avatar Batch Uploader** 列出放置在场景中且带有 Avatar Upload Settings 组件的虚拟形象，按项目标签和搜索筛选，并批量上传到 Windows、Android 和 iOS，支持自动拍摄缩略图、推迟重试、中止按钮和崩溃恢复，同时显示进度、结果以及可复制的日志。参见 [虚拟形象批量上传器](./Avatar-Batch-Uploader.md)。

## 资源工具

- [**文件夹图标**](./Folder-Icons.md)：为文件夹指定自定义的 Project 窗口图标，存储在文件夹内的 `FolderIcon.asset` 与 `FolderIcon.<ext>` 中；支持导入外部图片，并可在其自定义检视器中编辑图标。
- [**贴图容器**](./Texture-Containers.md)：创建 `.ykytexcontainer` 和 `.ykymaskcontainer` 资源，从图层或打包的遮罩通道生成 `Texture2D`，提供完整的贴图选项和按平台覆盖。
- [**Animator 参数曲线**](./Animator-Parameter-Curves.md)：编辑根 Animator 参数曲线，在指定帧添加或更新关键帧，并可就地修改关键帧数值。

## 设置

- **Tools &gt; YKYToolkit &gt; Preferences** 包含语言、主题色、常规开关（包括[包导入窗口](./Package-Import.md)的开关）、[包安全规则](./Package-Security-Rules.md)快捷入口、删除保护以及各历史记录的上限。参见 [首选项](./Preferences.md)。
- **Tools &gt; YKYToolkit &gt; Package Security Rules** 打开规则管理器，用于管理全局远程规则链接和项目规则。参见 [包安全规则](./Package-Security-Rules.md)。
- **Tools &gt; YKYToolkit &gt; Import Watcher Settings** 单独打开导入高亮设置。参见 [导入监视器](./Import-Watcher.md)。
