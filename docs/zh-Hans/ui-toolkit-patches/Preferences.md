# 首选项

在 Windows 打开 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 打开 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

![UI Toolkit Patches 首选项](/ui-toolkit-patches/preferences.png)

页面分为 **界面替换**、**Project 浏览器**、**Console**、**项目与搜索工具**、**内存与自动清理**与**编辑器性能**。标题栏的语言选择器可在英语、日语、简体中文与繁体中文之间切换包界面语言。

## 界面替换

| 设置 | 默认 | 效果 |
| --- | --- | --- |
| 覆盖 Animator 状态机检查器 | 开启 | 显示 [UI Toolkit Animator 状态机检查器](./Animator-State-Machine-Inspector.md)。关闭后使用 Unity 原生检查器。 |
| 覆盖 Prefab Overrides 窗口 | 开启 | 显示 [UI Toolkit Prefab Overrides 窗口](./Prefab-Overrides-Window.md)与 [Prefab 比较](./Prefab-Comparison.md)。关闭后使用 Unity 原生窗口。 |
| 覆盖 Unity 原生对话框 | 关闭 | 使用阻塞式 UI Toolkit 对话框替换 `EditorUtility.DisplayDialog` 与 `DisplayDialogComplex`。参见[上下文菜单与对话框](./Context-Menus.md)。 |
| 使用 UI Toolkit 上下文菜单 | 关闭 | 使用 UI Toolkit 菜单替换 Unity `GenericMenu`、菜单路径与自定义上下文弹出菜单。原生对象上下文菜单与主菜单栏下拉菜单不受影响。参见[上下文菜单与对话框](./Context-Menus.md)。 |

每个开关会在对应编辑器绘制时读取，因此更改会在下次打开或刷新该编辑器时生效。

## Project 浏览器

![Project 浏览器首选项](/ui-toolkit-patches/preferences-project-browser.png)

以下选项应用于 [Project 浏览器](./Project-Browser.md)重写。

| 设置 | 默认 | 效果 |
| --- | --- | --- |
| 重写 Project 浏览器（试验） | 关闭 | 使用 UI Toolkit 替换 Project 窗口的 IMGUI 内容，同时保留原生窗口宿主、工具栏扩展与项目回调。 |
| 在 Project 浏览器显示文件后缀 | 开启 | 在资源名称后显示扩展名（`.cs`、`.prefab`、`.asset` 等）。 |
| 交替行背景色 | 开启 | 在文件夹树与资源列表／网格中交替显示行背景。 |
| 文件夹与子资源层级线 | 开启 | 绘制连接文件夹与子资源的树形引导线。 |
| 文件夹内容图标叠加 | 开启 | 在文件夹图标上叠加主要文件类型的小图标。 |
| 自定义图标叠加 | 开启 | 安装 lilEditorToolbox 时，绘制其 Icon Overlay 数据中的各资源叠加贴图。 |
| 资源标记颜色 | 开启 | 使用 Asset Marker 颜色为列表行与网格图标着色。 |
| Unitypackage 导入高亮 | 开启 | 安装 lilEditorToolbox 时，高亮其选中 Unitypackage 导入的资源，并在包含它们的文件夹边缘显示标记。 |
| Prefab 信息标签 | 开启 | 在 Prefab 名称后显示类型标签（Regular、Variant、Variant: 父对象）。 |
| 材质 Variant 标签 | 开启 | 在材质变体上显示父材质名称的 Variant 标签。 |
| 材质渲染队列标签 | 开启 | 显示每个材质的渲染队列数值（`Q: ...`）。 |
| 材质 Shader 标签 | 开启 | 显示每个材质的 Shader 名称，不支持时显示 `ERROR MATERIAL`。 |

Project 浏览器外观选项默认全部开启；只有重写本身默认关闭。

## Console

![Console 首选项](/ui-toolkit-patches/preferences-console.png)

顶部开关控制 [Console 窗口](./Console-Window.md)重写；其余行配置日志条目与工具栏状态。

| 设置 | 默认 | 效果 |
| --- | --- | --- |
| 重写 Console 窗口 | 关闭 | 使用 UI Toolkit 视图替换原生 Console 窗口内容。 |
| 与 Unity Console 设置同步 | 关闭 | 让下方 Console 选项读取并写入 Unity 原生标志与 `ConsoleWindowLogLineCount`；关闭时使用包自己的值。 |
| 合并重复日志 | 开启 | 将重复日志合并为带数量气泡的单个区块。 |
| 显示时间戳 | 开启 | 在每个日志区块显示最后发生时间。 |
| 移除记录调用堆栈 | 将隐藏帧移到末尾 | None 不处理堆栈；Strip 移除 `HideInCallstack`／`StackTraceHidden` 帧；Move hidden frames to end 将其保留在末尾，使真实调用位置保持在最前。 |
| 使用等宽字体 | 关闭 | Console 条目与详情文字使用等宽字体。 |
| 日志行数 | 4 | 每个日志区块显示的最大行数（1–10）。 |
| 日志字体大小 | 11 | Console 日志条目与详情文字字体大小（8–24）。 |
| Clear on Play／Clear on Build／Clear on Recompile | Unity 设置 | 始终读写 Unity 原生 Console 标志。 |
| Error Pause | Unity 设置 | 始终读写 Unity 原生 Error Pause 设置。 |

开启同步时，**与 Unity Console 设置同步**下方的行会在首选项界面中禁用，数值跟随 Unity 原生设置。堆栈裁剪模式与 **日志字体大小** 始终由本包保存。

## 项目与搜索工具

![项目与搜索工具首选项](/ui-toolkit-patches/preferences-project-tools.png)

四项选项默认全部关闭。

| 设置 | 效果 |
| --- | --- |
| 加速高级对象选择器 | 从 Unity 高级对象选择器移除未建立索引的 Asset Database（All）提供程序，只保留已索引的 Project 与 Hierarchy 提供程序；Unity 内置资源不再列出。 |
| 修复 Asset Previewer 重绘循环 | 阻止悬停预览在每次编辑器更新时强制重绘 IMGUI Project 窗口；预览仍跟随鼠标并在移开时隐藏。 |
| 加速 Unity Search 索引 | 从 Unity 默认 Search 索引排除序列化对象属性（`p:` 属性查询不再匹配）。文件、类型、标签与文件夹搜索仍有效；切换后会在后台重建索引。 |
| 修复 Unity Search 文件夹错误 | 修复仅过滤查询在评分空文件名文件夹路径（例如以 `/` 结尾）时抛出 `IndexOutOfRangeException`，避免 `Failed to get fetch Project provider items` 与结果缺失。 |

## 内存与自动清理

![内存与自动清理首选项](/ui-toolkit-patches/preferences-memory.png)

| 设置 | 默认 | 效果 |
| --- | --- | --- |
| 自动卸载未使用资源 | 关闭 | 在编辑器空闲时定期调用 `EditorUtility.UnloadUnusedAssetsImmediate(true)`；编译、导入、播放或构建时跳过。 |
| 清理间隔（秒） | 120 | 自动清理间隔（15–3600）。一次清理释放少于 16 MB 时，间隔最多延长至 4 倍（上限 3600 秒）；手动清理或释放足够内存后重置。 |
| 内存压力阈值（MB） | 2048 | 分配内存高于此 MB 数且自上次清理以来至少增长 256 MB 时，额外执行清理（每 5 秒检查，最多每 30 秒一次）。 |
| 清理后裁剪工作集（Windows） | 关闭 | 清理后调用 `SetProcessWorkingSetSize(-1, -1)` 将未使用的工作集页面还给系统；可降低报告内存，但之后可能需从磁盘重新加载。 |
| 立即清理编辑器内存 | — | 立即卸载未使用资源并执行垃圾回收。相同操作也可从 **Tools &gt; UI Toolkit Patches &gt; Clean Up Editor Memory** 执行。 |

## 编辑器性能

![编辑器性能首选项](/ui-toolkit-patches/preferences-performance.png)

本区选项默认全部关闭。

| 设置 | 默认／范围 | 效果 |
| --- | --- | --- |
| 限制 Modular Avatar 骨架锁定 | 关闭 | 以 30 Hz 执行 Modular Avatar 骨架锁定更新，而非每次编辑器更新；锁定预览变换最多延迟 33 毫秒。 |
| 限制 NDMF 属性监视器 | 关闭 | 以 30 Hz 执行 NDMF `PropertyMonitor.CheckAllObjects`；属性更改最多延迟 33 毫秒。 |
| 限制编辑器更新频率 | 关闭 | 编辑时限制 `EditorApplication.update` 频率，避免被节流的重回调过度驱动其他每帧工作；编译、导入、播放或构建时跳过。 |
| 编辑器更新频率上限（Hz） | 120，15–240 | 启用限制器时每秒最大编辑器更新次数。 |
| 增加 Asset Import Worker 数量 | 关闭 | 将本项目的 Asset Import Worker 期望数量提高到 Unity 默认值以上；关闭后恢复之前的值。 |
| Asset Import Worker 数量 | 8，1–CPU 数量 | 本项目并行 Asset Import Worker 数量。 |
| 优化 lilEditorToolbox Hierarchy Polygon Counter | 关闭 | 使用每帧缓存的子树计数替代每次 Hierarchy 重绘重复调用 `GetComponentsInChildren` 与分配 `mesh.triangles`；保持相同多边形数量与标签。 |
| 优化 Mochie Shader Upgrader | 关闭 | 安装 Mochie's Unity Shaders 时，先按 shader GUID、变体 parent 与版本标记预筛选材质，并使用 Unity 后台 Progress API 与取消功能替代阻塞式扫描／升级进度条。 |

## 保存的首选项

所有包首选项按用户保存在 `EditorPrefs`，不会提交到版本控制。键使用前缀 `io.github.ykysnk.ui-toolkit-patches.`。

| 键后缀 | 类型 | 默认 |
| --- | --- | --- |
| `override-state-machine-inspector` | bool | `true` |
| `override-prefab-overrides-window` | bool | `true` |
| `override-native-dialogs` | bool | `false` |
| `use-ui-toolkit-context-menus` | bool | `false` |
| `rewrite-project-browser` | bool | `false` |
| `project-browser-show-suffix` | bool | `true` |
| `project-browser-alternating-background` | bool | `true` |
| `project-browser-hierarchy-lines` | bool | `true` |
| `project-browser-folder-content-overlay` | bool | `true` |
| `project-browser-icon-overlay` | bool | `true` |
| `project-browser-asset-marker` | bool | `true` |
| `project-browser-unitypackage-highlight` | bool | `true` |
| `project-browser-prefab-info` | bool | `true` |
| `project-browser-material-variant` | bool | `true` |
| `project-browser-material-queue` | bool | `true` |
| `project-browser-material-shader` | bool | `true` |
| `rewrite-console` | bool | `false` |
| `console.sync-with-unity` | bool | `false` |
| `console.collapse` | bool | `true` |
| `console.show-timestamp` | bool | `true` |
| `console.callstack-mode` | int | `2`（Move hidden frames to end） |
| `console.monospace` | bool | `false` |
| `console.max-lines` | int | `4` |
| `console.log-font-size` | int | `11` |
| `speed-up-advanced-object-picker` | bool | `false` |
| `fix-asset-previewer-repaint-loop` | bool | `false` |
| `speed-up-unity-search` | bool | `false` |
| `fix-unity-search-folder-score` | bool | `false` |
| `auto-cleanup-unused-assets` | bool | `false` |
| `auto-cleanup-interval-seconds` | int | `120` |
| `auto-cleanup-memory-threshold-mb` | int | `2048` |
| `trim-working-set-after-cleanup` | bool | `false` |
| `limit-editor-update-rate` | bool | `false` |
| `editor-update-rate-limit-hz` | int | `120` |
| `throttle-modular-avatar-armature-lock` | bool | `false` |
| `throttle-ndmf-property-monitor` | bool | `false` |
| `increase-asset-import-workers` | bool | `false` |
| `asset-import-worker-count` | int | `8` |
| `optimize-lil-editor-toolbox-polygon-counter` | bool | `false` |
| `optimize-mochie-shader-upgrader` | bool | `false` |

选择的界面语言由 `io.github.ykysnk.localization` 按包的本地化 ID 保存。
