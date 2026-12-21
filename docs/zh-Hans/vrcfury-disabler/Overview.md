# 概述

VRCFury Disabler（`io.github.ykysnk.vrcfury-disabler`）是一个仅限编辑器的 VPM 包，为 VRCFury 添加细粒度、可选开启的开关。每个开关都是一个 Harmony 补丁，用于禁用、修复或优化某一项具体的 VRCFury 行为：Avatar 构建修正、控制器与选单重写、资源与物理处理、自动升级、自定义进度窗口，以及 80 个可单独选择的 VRCFury 钩子。

全部 **139** 个开关默认关闭。所有开关关闭时，本包不会应用任何 Harmony 补丁，VRCFury 的行为与原生完全一致。

> **免责声明：** 如果使用并开启了 VRCFury Disabler 的任意功能，请不要向 VRCFury 官方维护者反馈问题。反馈前请关闭所有功能。所有功能都可以关闭。

## 包含内容

Unity 界面按顺序将开关分为七张卡片：

| 卡片 | UI 分组 | 开关数 | 涵盖内容 |
| --- | --- | ---: | --- |
| 进度窗口 | `window` | 1 | 用 Unity 原生进度条与 Console 日志替代 VRCFury 自定义构建进度弹窗。 |
| 优化 | `optimize` | 10 | 针对构建缓慢和编辑器开销的纯性能补丁；构建结果应与原生 VRCFury 一致。 |
| 修正 | `fixes` | 4 | 针对边界情况的逻辑修复与更窄的跳过开关。 |
| Avatar 结构 | `avatar` | 14 | VRCFury 在构建时对 Avatar 应用的结构性修复。 |
| 控制器与动画 | `controllers` | 12 | 控制器、参数、混合树与选单重写。 |
| 菜单、资源与物理 | `assets` | 8 | 选单图标、贴图、音频、物理、Gizmo 与 SPS 选单移动。 |
| 自动升级与钩子 | `hooks` | 90 | 10 个自动升级／启动开关，加上 80 个逐钩子开关。 |

合计 **139** 个开关。其中 **83** 个会显示红色的“需要重新载入脚本后才会生效。”提示：80 个逐钩子开关，以及 `sane_unity_settings`、`playmode_settings` 和 `keep_editoronly_longer`。

## 文档组织方式

- [安装](./Installation.md) 说明如何添加包、依赖要求以及设置保存位置。
- [界面](./Interface.md) 介绍窗口、Preferences 页面、卡片、开关行以及“全选／全不选”按钮。
- [重新载入](./Reloading.md) 解释重新载入横幅、待重载检测，以及为什么 83 个开关需要重新载入脚本。
- 139 个开关各自拥有独立页面，并在侧边栏和下方按 Unity 卡片分组。为了保持侧边栏清晰，80 个逐钩子开关在文档中拆成 8 个子组（Av3Emulator、其他包、VRChat SDK 界面、Unity 编辑器界面、VRChat SDK 虚拟形象、VRChat SDK 世界、Unity 编辑器、VRCFury 构建）；在 Unity 中它们全部位于同一个 **自动升级与钩子** 卡片。

每个开关页面结构一致：VRCFury 原本的行为、开启开关后的行为（以及关闭后恢复原本行为）、影响与风险、适用场景、技术细节表（开关 ID 与 `EditorPrefs` 键、UI 卡片、默认状态、是否需重载、补丁文件、补丁类、目标 VRCFury 类与方法、补丁类型），以及同组相关开关的链接。

## 依赖

| 包 | 最低版本 | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | 补丁加载器使用的 `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、反射辅助与日志。 |
| `io.github.ykysnk.localization` | `1.1.0` | 本地化窗口文本、标题栏语言选择器与实时文本绑定。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | 被修补的包。目标通过完整类型名与方法名反射解析；编译时从不引用 VRCFury 程序集。 |

三者都是 VPM 依赖，会随本包自动安装。需要 Unity 2022.3 或更高版本。详见[安装](./Installation.md)。

## 全部开关

### 进度窗口 (`window`)

- [禁用 VRCFury 进度窗口](./Progress-Window-Rewrite.md)

### 优化 (`optimize`)

- [优化控制器名称去重](./Optimize-Controller-Name-Dedup.md)
- [禁用动画绑定报告](./Disable-Animation-Binding-Report.md)
- [优化进度更新](./Optimize-Progress-Updates.md)
- [优化按类型查找组件](./Optimize-Get-Component.md)
- [优化着色器属性缓存](./Optimize-Shader-Property-Cache.md)
- [优化保存前验证](./Optimize-PreSave-Verifier.md)
- [优化菜单路径拆分](./Optimize-Menu-Path-Split.md)
- [优化生成资源文件名](./Optimize-Asset-Filename.md)
- [优化 Gizmo 选择更新](./Optimize-Gizmo-Selection.md)
- [优化 BlendShape 名称列表](./Optimize-Blendshape-Names.md)

### 修正 (`fixes`)

- [保留使用 Gesture 参数的图层](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 调试哈希重复](./Fix-Debug-HashSet.md)
- [修正 .dup. 菜单文件夹解析](./Fix-Menu-Dup-Folder.md)
- [仅在使用 SPS 时移动 SPS 菜单](./SPS-Menu-Move-Only-When-Used.md)

### Avatar 结构 (`avatar`)

- [禁用 Gesture/FX 图层移动逻辑](./Gesture-FX-Layer-Move.md)
- [禁用遮罩与基础图层自动修正逻辑](./Mask-Base-Fix.md)
- [禁用物件自动重命名逻辑](./Animation-Safe-Rename.md)
- [禁用 Prefab 覆盖还原逻辑](./Prefab-Override-Revert.md)
- [禁用移除多余 Avatar 逻辑](./Remove-Extra-Descriptors.md)
- [禁用 Animator 自动新增/修正逻辑](./Fix-Invalid-Animator.md)
- [禁用移除默认 Additive 逻辑](./Remove-Default-Controllers.md)
- [禁用修正人形髋部逻辑](./Fix-Humanoid-Hips.md)
- [禁用修正无效图层阵列逻辑](./Fix-Invalid-Layers.md)
- [禁用填补未设定可播放图层逻辑](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白动画逻辑](./Cleanup-Empty-Layers.md)
- [禁用 Write Defaults 自动修正逻辑](./Fix-Write-Defaults.md)
- [禁用修正控制器参数逻辑](./Fix-Bad-Controller-Params.md)
- [禁用重命名重复控制器逻辑](./Unique-Controller-Names.md)

### 控制器与动画 (`controllers`)

- [禁用取消同步 AAP 参数逻辑](./Unsync-AAP-Parameters.md)
- [禁用取消同步 VRChat 全局参数逻辑](./Unsync-VRC-Globals.md)
- [禁用拆分本地同步驱动器逻辑](./Local-Synced-Drivers.md)
- [禁用扁平化动画树逻辑](./Flatten-Trees.md)
- [禁用 Layer to Tree 优化逻辑](./Layer-To-Tree.md)
- [禁用加权 AAP 保护逻辑](./Fix-Partially-Weighted-Aaps.md)
- [禁用修正混合树长度逻辑](./Fix-Tree-Length.md)
- [禁用填补空动作逻辑](./Fix-Empty-Motion.md)
- [禁用分离描述符 BlendShape 逻辑](./Separate-Descriptor-Blendshapes.md)
- [禁用解决 Action 冲突逻辑](./Action-Conflict-Resolver.md)
- [禁用解决追踪冲突逻辑](./Tracking-Conflict-Resolver.md)
- [禁用菜单排序与清理逻辑](./Finalize-Menu.md)

### 菜单、资源与物理 (`assets`)

- [禁用启用 PhysBone 动画逻辑](./Fix-Animated-Physbones.md)
- [禁用修正粒子系统逻辑](./Fix-Particle-Systems.md)
- [禁用修正 Avatar 音频逻辑](./Fix-Audio.md)
- [禁用菜单图标优化逻辑](./Fix-Menu-Icon-Textures.md)
- [禁用修正 Mipmap Streaming 逻辑](./Fix-Mipmap-Streaming.md)
- [禁用新增调试参数逻辑](./Add-Debug-Parameter.md)
- [禁用隐藏新增 Gizmo 逻辑](./Hide-Annoying-Gizmos.md)
- [禁用 SPS 菜单移动逻辑](./SPS-Menu-Move.md)

### 自动升级与钩子 (`hooks`)

#### 通用开关

- [禁用参数压缩器逻辑](./Parameter-Compressor.md)
- [禁用升级到 VRCConstraint 逻辑](./Upgrade-To-VRC-Constraints.md)
- [禁用 SPS 触觉自动升级逻辑](./Auto-Upgrade-SPS.md)
- [禁用修正包围盒逻辑](./Bounding-Box-Fix.md)
- [禁用修正描述符碰撞体逻辑](./Original-Contacts-Fix.md)
- [禁用清理临时构建文件逻辑](./Avatar-Preprocess-Cleanup.md)
- [禁用抑制 SDK 警告逻辑](./Suppress-SDK-Warnings.md)
- [禁用变更 Unity 设置逻辑](./Sane-Unity-Settings.md)
- [禁用变更播放模式设置逻辑](./Playmode-Settings.md)
- [禁用延后移除 EditorOnly 逻辑](./Keep-Editoronly-Longer.md)

#### 钩子 · Av3Emulator (`hook-av3`)

- [禁用 Av3Emu advanced contacts fix](./Hook-Av3Emu-Advanced-Contacts-Fix.md)
- [禁用 Av3Emu sync time fix](./Hook-Av3Emu-Sync-Time-Fix.md)

#### 钩子 · 其他包 (`hook-other`)

- [禁用 Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [禁用 Gesture Manager advanced contacts fix](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [禁用 Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [禁用 Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [禁用 CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [禁用 Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)
- [禁用 AudioLink Play Mode refresh](./Hook-Audio-Link-Play-Mode-Refresh.md)

#### 钩子 · VRChat SDK 界面 (`hook-sdk-ui`)

- [禁用 SDK control panel in Play Mode](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [禁用 SDK builder tab default](./Hook-Default-To-Builder-Tab.md)
- [禁用 Hide Unity 2022 recommendation](./Hook-Hide-Unity-2022-Recommendation.md)
- [禁用 Hide generated XR settings](./Hook-Hide-XR-Settings.md)
- [禁用 Expression parameter inspector fix](./Hook-Fix-Expression-Parameter-Inspector.md)
- [禁用 SDK inspector saving fix](./Hook-Fix-Inspector-Saving.md)
- [禁用 Layer mask undo fix](./Hook-Fix-Layer-Mask-Undo.md)
- [禁用 Destroyed avatar selector fix](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [禁用 Test upload thumbnail error fix](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [禁用 Contact receiver inspector refresh](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [禁用 Remove dead SDK editors](./Hook-Remove-Dead-Editors.md)
- [禁用 Skip TMP Essentials prompt](./Hook-Skip-TMP-Essentials-Prompt.md)
- [禁用 Suppress blueprint warning](./Hook-Suppress-Blueprint-Warning.md)
- [禁用 SDK validator platform fix](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [禁用 Unowned avatar clear crash fix](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [禁用 Allow missing Animator error fix](./Hook-Allow-Missing-Animator.md)

#### 钩子 · Unity 编辑器界面 (`hook-unity-ui`)

- [禁用 VRCFury editor menus](./Hook-Editor-Menu.md)
- [禁用 Avatar Add Component menu cleanup](./Hook-Avatar-Component-Menu.md)
- [禁用 Compact collapsed inspector headers](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [禁用 Cache BlendTree editor ranges](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [禁用 Animator layer scroll fix](./Hook-Fix-Animator-Layer-Scroll.md)
- [禁用 BlendTree parameter sync optimization](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [禁用 Focus Project on asset ping](./Hook-Focus-Project-On-Asset-Ping.md)
- [禁用 InputField validate during refresh fix](./Hook-Input-Field-On-Validate-During-Refresh.md)
- [禁用 Open sub-asset clip in Animation window](./Hook-Open-Animation-Clip.md)
- [禁用 Prevent state drag in live link](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [禁用 Release disposed list binding fix](./Hook-Release-Disposed-List-Binding.md)
- [禁用 SPS selection outline filter](./Hook-SPS-Selection-Outline.md)
- [禁用 Animator preview in Play Mode fix](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [禁用 Duplicate Animator window fix](./Hook-Fix-Dup-Animator-Window.md)

#### 钩子 · VRChat SDK 虚拟形象 (`hook-sdk-avatar`)

- [禁用 Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [禁用 Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [禁用 Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [禁用 Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [禁用 Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [禁用 Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [禁用 Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [禁用 Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [禁用 Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [禁用 Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [禁用 Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [禁用 Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [禁用 Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [禁用 Stop SDK SaveAssets on domain reload](./Hook-Fix-VRCSDK-Saving-Everything-On-Domain-Reload.md)
- [禁用 XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [禁用 Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [禁用 SDK validation whitelist](./Hook-Whitelist-Patch.md)
- [禁用 Parallel import settings fix](./Hook-Fix-Parallel-Import-Settings.md)

#### 钩子 · VRChat SDK 世界 (`hook-sdk-world`)

- [禁用 Restore Udon materials for Play Mode](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [禁用 ClientSim EditorOnly cleanup timing fix](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [禁用 ClientSim networking reset fix](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [禁用 ClientSim player storage save gate](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [禁用 Disable UdonBehaviour OnDisable in teardown](./Hook-Disable-Udon-Behaviour-On-Disable-Outside-Playmode.md)
- [禁用 World build flag on Build and Reload](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [禁用 Speed up UdonSharp upgrades](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [禁用 Suppress Udon console spam](./Hook-Suppress-Udon-Console-Spam.md)
- [禁用 UdonSharp script creation path fix](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [禁用 UdonSharp inspector first-draw fix](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [禁用 Udon serialization null crash fix](./Hook-Value-Cannot-Be-Null-Fix.md)

#### 钩子 · Unity 编辑器 (`hook-unity`)

- [禁用 Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [禁用 Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [禁用 Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [禁用 Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [禁用 Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [禁用 Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)
- [禁用 Skip postprocessors for VRCFury writes](./Hook-Skip-Asset-Postprocessors-For-Vrcf-Asset-Writes.md)

#### 钩子 · VRCFury 构建 (`hook-build`)

- [禁用 Prefab fix before SDK clone](./Hook-Prefab-Fix.md)
- [禁用 Run preprocessors only once](./Hook-Run-Preprocessors-Only-Once-Patch.md)
- [禁用 Log avatar preprocessor timings](./Hook-Log-Avatar-Preprocessors.md)
- [禁用 Prevent debug component deletion](./Hook-Prevent-Component-Deletion.md)
- [禁用 Upload-finish callback cleanup](./Hook-When-Blueprint-ID-Ready.md)
