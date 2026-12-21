# 功能列表

工具包新增的全部内容，按出现位置分组。详细说明在链接的页面中。

## 窗口

- [**UPM 安装器**](./UPM-Installer.md) —— 安装、删除和更新 UPM 包；按项目保存的包列表；把列表复制为 JSON 的生成器；
  只添加有新版本的包的更新检查。
- [**包导入窗口**](./Package-Import.md) —— 用 UI Toolkit 窗口替换 Unity 的 Import Unity Package 对话框，显示包树、
  贴图、材质、模型、预制体和文本的预览，并在导入前执行静态安全检查。
- [**包安全规则**](./Package-Security-Rules.md) —— 包安全检查背后的 JSON 驱动静态规则，包含 52 条随包内置规则、
  项目规则、旧版规则加载器以及全局远程规则链接。
- [**导入监视器**](./Import-Watcher.md) —— 每个编辑器会话一份日志，记录 Unity 导入了哪些资源，按日期与时间分组；支持搜索、刷新
  和清除；已不存在的资源会标为红色。
- [**导入监视器设置**](./Import-Watcher.md) —— 高亮颜色与持续时间、按扩展名的颜色以及历史记录的数量。
- [**删除历史**](./Import-Watcher.md) —— 会话中被删除或重新创建的路径，包含路径、GUID、扩展名和时间；两个值都可以
  复制；记录数量可配置。
- [**Unity 资源监视器**](./Tools.md) —— 七个实时计数，每 100 毫秒刷新一次。
- [**Transform 表达式**](./Transform-Inspector.md) —— 每个表达式的可搜索速查表，示例点击即可复制。
- [**文件夹图标**](./Folder-Icons.md) —— 为每个文件夹指定存储在文件夹内的 `FolderIcon.asset` 与
  `FolderIcon.<ext>` 中的 Project 窗口图标，支持导入外部图片和自定义资源检视器。
- [**贴图容器**](./Texture-Containers.md) —— `.ykytexcontainer` 和 `.ykymaskcontainer` 资源，从图层或打包的遮罩
  通道生成 `Texture2D`，支持高级贴图选项和按平台覆盖。
- [**Animator 参数曲线**](./Animator-Parameter-Curves.md) —— 编辑根 Animator 参数曲线，在指定帧添加关键帧，并可就地
  修改关键帧数值，支持实时刷新。
- [**事件泄漏检测器**](./Event-Leak-Detector.md) —— 检查已打开场景、选中资源和预制体中序列化的 UnityEvent 持久
  监听器，发现目标缺失、方法缺失、签名不匹配、重复以及无法解析的目标类型。
- [**性能诊断**](./Performance-Diagnostics.md) —— 编辑器卡顿诊断：实时指标、主线程停顿监视器，以及按需执行的
  场景复杂度与项目资源扫描。
- [**脚本浏览器**](./Script-Browser.md) —— 分别扫描 `Assets/` 和 `Packages/` 下的 `.cs` 脚本，提供文件夹树、
  元数据与源代码搜索以及详细信息窗格。
- [**虚拟形象批量上传器**](./Avatar-Batch-Uploader.md) —— 在仅限编辑器的 Avatar Upload Settings 组件中保存
  每个虚拟形象的上传元数据，用项目标签为放置在场景中的虚拟形象建立索引，并支持自动拍摄缩略图、推迟重试、中止按钮和崩溃恢复，带进度和结果地批量上传到 Windows、Android 和 iOS。
- [**首选项**](./Preferences.md) —— 语言、主题色、常规开关、包安全规则入口、删除保护以及两个历史记录的上限。

## 工具菜单

- **Clear Shader Cache** —— 删除 Unity 已编译的着色器缓存。
- **Force Clear Temp Files** —— 删除项目的 `Temp` 文件夹；Unity 会重新构建它。
- **Clear Empty Folder** —— 在确认并显示数量后移除空文件夹。
- **Allow Async Compilation** —— 后台着色器编译；勾选状态表示当前状态。
- **Set Object and Tag** —— 在普通对象与仅在编辑器中可见的对象之间切换所选内容。
- **Discord SDK Initialize / Restart / Shutdown** —— 控制可选的编辑器 Rich Presence。

## Assets 菜单

- **Asset Backup** —— 把选中的资源复制到一个带时间戳的备份文件夹。
- **Asset GUID Copy** —— 复制选中资源的 GUID。
- **Delete Selected** —— 通过确认对话框删除，并把路径记录到删除历史中。

## Create 菜单

- **Texture Container** 和 **Mask Texture Container** 在 `Assets > Create > YKYToolkit` 下创建 `.ykytexcontainer` /
  `.ykymaskcontainer` 资源。

## Animator 参数曲线

`Animator Parameter Curves` 可从 `Tools > YKYToolkit`、`Assets > YKYToolkit` 以及 Animation 窗口选项卡的右键菜单
（`YKY Toolkit > Animator Parameter Curves...`）打开。

## GameObject 与组件菜单

- **Set Object and Tag** —— 停用对象并把它标记为 `EditorOnly`，同时记住之前的标签和激活状态；再次执行会同时恢复两者。
- **Copy All Components** / **Paste All Components** —— 把一个对象的所有组件移到另一个对象。
- **Paste All Components With Transform** —— 同上，并同时应用变换。
- **Copy Transform Tree** / **Paste Transform Tree** —— 复制或粘贴包含变换和组件的整个层级。
- **Convert Unity Constraint To VRC Constraint** / **Convert VRC Constraint To Unity Constraint** —— 在保留设置的情况下
  互换两种约束类型。
- **Delete Selected** —— 与 Assets 菜单中相同的删除操作。

## Transform 检视器

默认的 Transform 检视器被一个增强版替换：

- **局部空间** 和 **世界空间** 两张卡片，各自包含位置、旋转和缩放。
- 每个字段都支持算术：`2 + 3`、`10 / 4`、`1.5 * 2`；结果会应用到所有选中对象。
- 输入时显示表达式建议，可用 `↑`/`↓`、Enter 和 Tab 选择。
- 整张卡片和单个属性都支持复制、粘贴、随机和重置。
- 缩放上的链接按钮用于切换等比约束。
- 对齐：参考模式（轴心、底部、中心）、**对齐到父级**、通过射线检测的 **对齐到地面**，以及 **清除父级**。
- **锁定变换**，会为该对象禁用整个检视器。
- **层级路径**，带复制按钮。
- 位置、旋转和缩放的 **小数位数**（`-1` 关闭舍入）。
- **默认 UI**，会展开 Unity 自带的检视器以处理预制体覆盖。
- 多对象编辑时显示共同值，不同之处显示为 `—`，并且所有修改都经过 `Undo`。

## Project 窗口

- 导入的资源会被高亮颜色覆盖一小段时间，然后淡出。
- 每个文件扩展名可以有自己的颜色，在图标视图中显示为边框，在列表视图中显示为下划线。
- 接收到文件的文件夹也会被高亮。
- 文件夹可以拥有自定义图标，存储在文件夹内的 `FolderIcon.asset` 和 `FolderIcon.<ext>` 中；参见
  [文件夹图标](./Folder-Icons.md)。

## 编辑器行为

- **包导入窗口**：打开 `.unitypackage` 时会使用带预览和静态[包安全规则](./Package-Security-Rules.md)扫描的
  [包导入窗口](./Package-Import.md)；High/Critical 问题会阻止导入，除非明确覆盖。可在[首选项](./Preferences.md)中切换，
  以恢复 Unity 的对话框。
- **删除保护**：`Assets` 和 `Packages` 始终拒绝删除，可以在 [首选项](./Preferences.md) 中添加更多目录。
- **删除所选时的警告窗口**：对话框会列出将被移除的内容，并且可以关闭。
- **允许异步编译** 可以从菜单或首选项切换。
- **启用 Discord Rich Presence** 会显示项目与当前场景，并且可以完全关闭。
- **窗口翻译**：英语、日语、简体中文和繁体中文，在首选项中切换。
- **主题色**：一个颜色，用于所有窗口和 Transform 检视器中的小节标题、高亮与按钮。
