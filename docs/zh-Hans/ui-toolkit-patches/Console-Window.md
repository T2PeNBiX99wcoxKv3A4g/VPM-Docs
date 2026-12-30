# Console 窗口

Console 重写使用 UI Toolkit 视图替换 Unity 原生 Console 窗口内容，同时保留原生 Console 窗口、标签页与日志存储。它增加了搜索、合并重复日志、可点击文件路径、每条日志行数限制、可调整大小的详情面板与日志字体大小。

在[首选项](./Preferences.md)中启用 **重写 Console 窗口**。此项默认关闭；关闭后恢复原生 Console 窗口。

![Console 窗口：工具栏、日志条目与详情面板](/ui-toolkit-patches/console-window.png)

## 工具栏

- **Clear** 及其下拉菜单：**Clear on Play**、**Clear on Build**、**Clear on Recompile**。
- **Collapse** 合并重复日志，以及 **Error Pause** 在出错时暂停播放模式。
- Editor／连接的 Player 下拉菜单与 **Settings** 菜单。
- 带字段内清除按钮的**搜索**字段。
- 可点击的**信息**、**警告**与**错误**计数按钮，用于切换对应日志筛选。

## 日志列表

每个日志块显示严重程度图标，以及配置的单行消息和堆栈行数（默认 4 行，可在首选项调整 1–10 行）。启用 **Collapse** 时，重复条目显示数量气泡。日志顺序按最后发生时间排列：相同日志再次出现时，其区块移至底部并更新时间。

列表位于底部时跟随新日志；向上滚动后保留滚动位置。单击区块会选中它，并在有对象上下文时选中并定位该对象；双击打开其源文件。选中区块保持高亮。

## 详情面板

可调整大小的底部详情面板显示完整选中日志，支持自动换行、文字选择／复制，以及可打开记录文件与行号的文件路径超链接。其工具栏包含 **Copy Log** 与 **Open Source**，复制后会短暂显示反馈。超链接只出现在详情面板，不出现在列表行。

右键点击日志块可 **Copy Log**、**Copy Message**（不含时间戳与堆栈）、**Open Source** 与 **Select Context Object**。右键点击空白列表区域可 **Copy Visible Logs** 或清空 Console。

## 键盘与堆栈模式

| 按键 | 操作 |
| --- | --- |
| `Ctrl+F` | 聚焦搜索字段 |
| `Escape` | 清除搜索（或关闭当前弹出菜单） |
| `Up`／`Down` | 已选中区块时切换选中的日志 |
| `Enter` | 打开选中日志的源文件 |
| `Ctrl+C` | 复制选中的日志 |

**Strip logging callstack** 有三种模式：

- **None**：不处理堆栈。
- **Strip logging callstack**：移除标记了 `HideInCallstack` 或 `StackTraceHidden` 的方法帧，将 Unity 式裁剪扩展到两种属性。
- **Move hidden frames to end**（默认）：保留这些帧但移至可见调用堆栈之后，使真实调用位置保持在最前。

## 选项与首选项

[首选项](./Preferences.md)的 Console 区域提供与窗口内 Settings 菜单相同的选项：**Sync with Unity Console Settings**、**Collapse**、**Show Timestamp**、堆栈模式、**Use Monospace font**、**Log Entry Lines**（1–10）、**Log Font Size**（8–24，默认 11）、**Clear on Play／Build／Recompile**、**Error Pause** 与原生 Stack Trace Logging 子菜单。

**Clear on Play**、**Clear on Build**、**Clear on Recompile** 与 **Error Pause** 始终读写 Unity 原生 Console 设置。开启 **Sync with Unity Console Settings** 时，其余 Console 选项也会跟随并编辑 Unity 原生标志与 `ConsoleWindowLogLineCount`；关闭时由本包保存各自的值。堆栈裁剪模式与日志字体大小不受 Unity 设置影响。

在[首选项](./Preferences.md)关闭 **重写 Console 窗口** 会恢复原生 Console 窗口。
