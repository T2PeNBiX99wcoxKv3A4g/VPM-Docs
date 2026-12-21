# 安装

VRCFury Disabler 是 VPM 包 `io.github.ykysnk.vrcfury-disabler`。它通过 VPM 仓库列表 <https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/> 分发，源码与发布版本位于 [GitHub](https://github.com/T2PeNBiX99wcoxKv3A4g/VPM.VRCFuryDisabler)。

## 使用 VPM 客户端安装

1. 在 ALCOM 的 VPM 仓库设置（**Add Repository**）或 VPM CLI 中添加仓库列表 `https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/index.json`。
2. 从包列表中将 **VRCFury Disabler**（`io.github.ykysnk.vrcfury-disabler`）安装到 Unity 项目。
3. 让 VPM 解析依赖；依赖包会随本包一起安装。

## 环境要求

- **Unity 2022.3** 或更高版本（`package.json` 中 `"unity": "2022.3"`）。
- **VRCFury**（`com.vrcfury.vrcfury`）**1.1384.0 或更高版本**。所有补丁目标都通过完整类型名和方法名反射解析，编译时从不引用 VRCFury 程序集。如果 VRCFury 更新改变了目标，缺失的目标会由工具包补丁框架记录为警告，该开关不会生效。
- **仅限编辑器**：程序集只针对编辑器编译（`includePlatforms: ["Editor"]`），不会向 Avatar 或世界添加运行时组件或资源。
- **VRChat SDK 包为可选项**。编辑器程序集声明了 `com.vrchat.base`（`VRCF_DISABLER_BASE`）、`com.vrchat.avatars`（`VRCF_DISABLER_AVATARS`）和 `com.vrchat.worlds`（`VRCF_DISABLER_WORLDS`）的版本定义：Avatar 与世界进度窗口补丁只在对应 SDK 包存在时才会编译。其余开关无需这些 SDK 包即可工作。

## 依赖

三个依赖都在 `package.json` 中声明为 VPM 依赖，会随本包自动安装：

| 包 | 最低版本 | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | 补丁加载器使用的 `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、反射辅助、`ExportsPatchLoader` 与日志。 |
| `io.github.ykysnk.localization` | `1.1.0` | 本地化的窗口与 Preferences 文本、标题栏语言选择器，以及通过 `UpdateHelper` 的实时文本绑定。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | 被修补的包；其类和方法在运行时按完整名称查找。 |

补丁加载器通过 `[assembly: ExportsPatchLoader(typeof(Loader))]` 导出，其 Harmony ID 为 `io.github.ykysnk.vrcfury-disabler.patches`。

## 设置保存位置

每个开关都是按用户保存在 Unity `EditorPrefs` 中的布尔值，键为前缀 `io.github.ykysnk.vrcfury-disabler.` 加上开关 ID，例如 `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite`。所有键的默认值都是 `false`（关闭）。

- `EditorPrefs` 在同一用户和编辑器环境打开的所有 Unity 项目之间共享。它不会保存在项目中，也不会提交到版本控制。
- 独立窗口与 Preferences 页面读写同一组键，因此始终显示相同的值。在任一视图中更改开关，另一个视图会实时更新。
- 选定的 UI 语言由 `io.github.ykysnk.localization` 按包 ID `io.github.ykysnk.vrcfury-disabler` 保存。
- 卸载本包不会删除 `EditorPrefs` 键。如果希望保持干净状态，请在卸载前关闭所有开关（或使用各卡片的 **全不选** 按钮）。

## 安装之后

- 打开 **Tools &gt; VRCFury Disabler** 或 **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS 上为 **Unity &gt; Preferences &gt; VRCFury Disabler**）。
- 所有开关初始均为关闭，因此在启用开关之前，安装本包不会改变任何行为。
- 顶部免责声明、卡片、**全选** / **全不选** 按钮和重新载入横幅见[界面](./Interface.md)与[重新载入](./Reloading.md)。

## 更新

照常通过 VPM 客户端更新包。由于补丁目标在运行时按完整类型名和方法名解析，VRCFury 更新重命名或删除目标不会破坏编译；受影响的补丁会记录找不到目标的警告，并在 VRCFury Disabler 更新前保持无效。如果启用了任何开关并想反馈问题，请先关闭所有功能；参见[概述](./Overview.md)中的免责声明。
