# 概述

VRCFury Disabler（`io.github.ykysnk.vrcfury-disabler`）是一個僅限編輯器的 VPM 套件，為 VRCFury 加入細緻、可選開啟的開關。每個開關都是一個 Harmony 修補，用於停用、修復或最佳化某一項具體的 VRCFury 行為：Avatar 建置修正、控制器與選單改寫、資源與物理處理、自動升級、自訂進度視窗，以及 80 個可個別選擇的 VRCFury 鉤子。

全部 **139** 個開關預設關閉。所有開關關閉時，本套件不會套用任何 Harmony 修補，VRCFury 的行為與原生完全一致。

> **免責聲明：** 如果使用並開啟了 VRCFury Disabler 的任意功能，請不要向 VRCFury 官方維護者回報問題。回報前請關閉所有功能。所有功能都可以關閉。

## 包含內容

Unity 介面依序將開關分為七張卡片：

| 卡片 | UI 分組 | 開關數 | 涵蓋內容 |
| --- | --- | ---: | --- |
| 進度視窗 | `window` | 1 | 以 Unity 原生進度條與 Console 日誌取代 VRCFury 自訂建置進度彈窗。 |
| 最佳化 | `optimize` | 10 | 針對建置緩慢與編輯器開銷的純效能修補；建置結果應與原生 VRCFury 一致。 |
| 修正 | `fixes` | 4 | 針對邊界情況的邏輯修復與較窄的略過開關。 |
| Avatar 結構 | `avatar` | 14 | VRCFury 在建置時對 Avatar 套用的結構性修復。 |
| 控制器與動畫 | `controllers` | 12 | 控制器、參數、混合樹與選單改寫。 |
| 選單、資源與物理 | `assets` | 8 | 選單圖示、貼圖、音訊、物理、Gizmo 與 SPS 選單搬移。 |
| 自動升級與鉤子 | `hooks` | 90 | 10 個自動升級／啟動開關，加上 80 個逐鉤子開關。 |

合計 **139** 個開關。其中 **83** 個會顯示紅色的「需要重新載入腳本後才會生效。」提示：80 個逐鉤子開關，以及 `sane_unity_settings`、`playmode_settings` 和 `keep_editoronly_longer`。

## 文件組織方式

- [安裝](./Installation.md) 說明如何加入套件、相依需求以及設定儲存位置。
- [介面](./Interface.md) 介紹視窗、Preferences 頁面、卡片、開關列以及「全選／全不選」按鈕。
- [重新載入](./Reloading.md) 解釋重新載入橫幅、待重載偵測，以及為什麼 83 個開關需要重新載入腳本。
- 139 個開關各自擁有獨立頁面，並在側邊欄和下方依 Unity 卡片分組。為了保持側邊欄清晰，80 個逐鉤子開關在文件中拆成 8 個子群組（Av3Emulator、其他套件、VRChat SDK 介面、Unity 編輯器介面、VRChat SDK 虛擬形象、VRChat SDK 世界、Unity 編輯器、VRCFury 建置）；在 Unity 中它們全部位於同一個 **自動升級與鉤子** 卡片。

每個開關頁面結構一致：VRCFury 原本的行為、開啟開關後的行為（以及關閉後恢復原本行為）、影響與風險、適用時機、技術細節表（開關 ID 與 `EditorPrefs` 鍵、UI 卡片、預設狀態、是否需重載、修補檔案、修補類別、目標 VRCFury 類別與方法、修補類型），以及同組相關開關的連結。

## 相依套件

| 套件 | 最低版本 | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | 修補載入器使用的 `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、反射輔助與日誌。 |
| `io.github.ykysnk.localization` | `1.1.0` | 在地化視窗文字、標題列語言選擇器與即時文字繫結。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | 被修補的套件。目標透過完整型別名稱與方法名稱反射解析；編譯時從不參照 VRCFury 組件。 |

三者都是 VPM 相依，會隨本套件自動安裝。需要 Unity 2022.3 或更高版本。詳見[安裝](./Installation.md)。

## 全部開關

### 進度視窗 (`window`)

- [禁用 VRCFury 進度視窗](./Progress-Window-Rewrite.md)

### 最佳化 (`optimize`)

- [最佳化控制器名稱去重](./Optimize-Controller-Name-Dedup.md)
- [禁用動畫綁定報告](./Disable-Animation-Binding-Report.md)
- [最佳化進度更新](./Optimize-Progress-Updates.md)
- [最佳化依類型尋找元件](./Optimize-Get-Component.md)
- [最佳化著色器屬性快取](./Optimize-Shader-Property-Cache.md)
- [最佳化儲存前驗證](./Optimize-PreSave-Verifier.md)
- [最佳化選單路徑拆分](./Optimize-Menu-Path-Split.md)
- [最佳化產生資源檔名](./Optimize-Asset-Filename.md)
- [最佳化 Gizmo 選擇更新](./Optimize-Gizmo-Selection.md)
- [最佳化 BlendShape 名稱清單](./Optimize-Blendshape-Names.md)

### 修正 (`fixes`)

- [保留使用 Gesture 參數的圖層](./Fix-Gesture-Parameter-Layers.md)
- [修正 Avatar 除錯雜湊重複](./Fix-Debug-HashSet.md)
- [修正 .dup. 選單資料夾解析](./Fix-Menu-Dup-Folder.md)
- [僅在使用 SPS 時移動 SPS 選單](./SPS-Menu-Move-Only-When-Used.md)

### Avatar 結構 (`avatar`)

- [禁用 Gesture/FX 圖層搬移邏輯](./Gesture-FX-Layer-Move.md)
- [禁用遮罩與基礎圖層自動修正邏輯](./Mask-Base-Fix.md)
- [禁用物件自動重新命名邏輯](./Animation-Safe-Rename.md)
- [禁用 Prefab 覆寫還原邏輯](./Prefab-Override-Revert.md)
- [禁用移除多餘 Avatar 邏輯](./Remove-Extra-Descriptors.md)
- [禁用 Animator 自動新增/修正邏輯](./Fix-Invalid-Animator.md)
- [禁用移除預設 Additive 邏輯](./Remove-Default-Controllers.md)
- [禁用修正人形髖部邏輯](./Fix-Humanoid-Hips.md)
- [禁用修正無效圖層陣列邏輯](./Fix-Invalid-Layers.md)
- [禁用填補未設定可播放圖層邏輯](./Fill-Unset-Playable-Layers.md)
- [禁用清理空白動畫邏輯](./Cleanup-Empty-Layers.md)
- [禁用 Write Defaults 自動修正邏輯](./Fix-Write-Defaults.md)
- [禁用修正控制器參數邏輯](./Fix-Bad-Controller-Params.md)
- [禁用重新命名重複控制器邏輯](./Unique-Controller-Names.md)

### 控制器與動畫 (`controllers`)

- [禁用取消同步 AAP 參數邏輯](./Unsync-AAP-Parameters.md)
- [禁用取消同步 VRChat 全域參數邏輯](./Unsync-VRC-Globals.md)
- [禁用拆分本地同步驅動器邏輯](./Local-Synced-Drivers.md)
- [禁用扁平化動畫樹邏輯](./Flatten-Trees.md)
- [禁用 Layer to Tree 最佳化邏輯](./Layer-To-Tree.md)
- [禁用加權 AAP 保護邏輯](./Fix-Partially-Weighted-Aaps.md)
- [禁用修正混合樹長度邏輯](./Fix-Tree-Length.md)
- [禁用填補空動作邏輯](./Fix-Empty-Motion.md)
- [禁用分離描述符 BlendShape 邏輯](./Separate-Descriptor-Blendshapes.md)
- [禁用解決 Action 衝突邏輯](./Action-Conflict-Resolver.md)
- [禁用解決追蹤衝突邏輯](./Tracking-Conflict-Resolver.md)
- [禁用選單排序與清理邏輯](./Finalize-Menu.md)

### 選單、資源與物理 (`assets`)

- [禁用啟用 PhysBone 動畫邏輯](./Fix-Animated-Physbones.md)
- [禁用修正粒子系統邏輯](./Fix-Particle-Systems.md)
- [禁用修正 Avatar 音訊邏輯](./Fix-Audio.md)
- [禁用選單圖示最佳化邏輯](./Fix-Menu-Icon-Textures.md)
- [禁用修正 Mipmap Streaming 邏輯](./Fix-Mipmap-Streaming.md)
- [禁用新增除錯參數邏輯](./Add-Debug-Parameter.md)
- [禁用隱藏新增 Gizmo 邏輯](./Hide-Annoying-Gizmos.md)
- [禁用 SPS 選單搬移邏輯](./SPS-Menu-Move.md)

### 自動升級與鉤子 (`hooks`)

#### 通用開關

- [禁用參數壓縮器邏輯](./Parameter-Compressor.md)
- [禁用升級到 VRCConstraint 邏輯](./Upgrade-To-VRC-Constraints.md)
- [禁用 SPS 觸覺自動升級邏輯](./Auto-Upgrade-SPS.md)
- [禁用修正包圍盒邏輯](./Bounding-Box-Fix.md)
- [禁用修正描述符碰撞體邏輯](./Original-Contacts-Fix.md)
- [禁用清理暫存建置檔案邏輯](./Avatar-Preprocess-Cleanup.md)
- [禁用抑制 SDK 警告邏輯](./Suppress-SDK-Warnings.md)
- [禁用變更 Unity 設定邏輯](./Sane-Unity-Settings.md)
- [禁用變更播放模式設定邏輯](./Playmode-Settings.md)
- [禁用延後移除 EditorOnly 邏輯](./Keep-Editoronly-Longer.md)

#### 鉤子 · Av3Emulator (`hook-av3`)

- [停用 Av3Emu advanced contacts fix](./Hook-Av3Emu-Advanced-Contacts-Fix.md)
- [停用 Av3Emu sync time fix](./Hook-Av3Emu-Sync-Time-Fix.md)

#### 鉤子 · 其他套件 (`hook-other`)

- [停用 Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [停用 Gesture Manager advanced contacts fix](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [停用 Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [停用 Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [停用 CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [停用 Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)
- [停用 AudioLink Play Mode refresh](./Hook-Audio-Link-Play-Mode-Refresh.md)

#### 鉤子 · VRChat SDK 介面 (`hook-sdk-ui`)

- [停用 SDK control panel in Play Mode](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [停用 SDK builder tab default](./Hook-Default-To-Builder-Tab.md)
- [停用 Hide Unity 2022 recommendation](./Hook-Hide-Unity-2022-Recommendation.md)
- [停用 Hide generated XR settings](./Hook-Hide-XR-Settings.md)
- [停用 Expression parameter inspector fix](./Hook-Fix-Expression-Parameter-Inspector.md)
- [停用 SDK inspector saving fix](./Hook-Fix-Inspector-Saving.md)
- [停用 Layer mask undo fix](./Hook-Fix-Layer-Mask-Undo.md)
- [停用 Destroyed avatar selector fix](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [停用 Test upload thumbnail error fix](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [停用 Contact receiver inspector refresh](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [停用 Remove dead SDK editors](./Hook-Remove-Dead-Editors.md)
- [停用 Skip TMP Essentials prompt](./Hook-Skip-TMP-Essentials-Prompt.md)
- [停用 Suppress blueprint warning](./Hook-Suppress-Blueprint-Warning.md)
- [停用 SDK validator platform fix](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [停用 Unowned avatar clear crash fix](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [停用 Allow missing Animator error fix](./Hook-Allow-Missing-Animator.md)

#### 鉤子 · Unity 編輯器介面 (`hook-unity-ui`)

- [停用 VRCFury editor menus](./Hook-Editor-Menu.md)
- [停用 Avatar Add Component menu cleanup](./Hook-Avatar-Component-Menu.md)
- [停用 Compact collapsed inspector headers](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [停用 Cache BlendTree editor ranges](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [停用 Animator layer scroll fix](./Hook-Fix-Animator-Layer-Scroll.md)
- [停用 BlendTree parameter sync optimization](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [停用 Focus Project on asset ping](./Hook-Focus-Project-On-Asset-Ping.md)
- [停用 InputField validate during refresh fix](./Hook-Input-Field-On-Validate-During-Refresh.md)
- [停用 Open sub-asset clip in Animation window](./Hook-Open-Animation-Clip.md)
- [停用 Prevent state drag in live link](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [停用 Release disposed list binding fix](./Hook-Release-Disposed-List-Binding.md)
- [停用 SPS selection outline filter](./Hook-SPS-Selection-Outline.md)
- [停用 Animator preview in Play Mode fix](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [停用 Duplicate Animator window fix](./Hook-Fix-Dup-Animator-Window.md)

#### 鉤子 · VRChat SDK 虛擬形象 (`hook-sdk-avatar`)

- [停用 Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [停用 Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [停用 Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [停用 Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [停用 Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [停用 Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [停用 Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [停用 Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [停用 Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [停用 Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [停用 Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [停用 Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [停用 Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [停用 Stop SDK SaveAssets on domain reload](./Hook-Fix-VRCSDK-Saving-Everything-On-Domain-Reload.md)
- [停用 XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [停用 Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [停用 SDK validation whitelist](./Hook-Whitelist-Patch.md)
- [停用 Parallel import settings fix](./Hook-Fix-Parallel-Import-Settings.md)

#### 鉤子 · VRChat SDK 世界 (`hook-sdk-world`)

- [停用 Restore Udon materials for Play Mode](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [停用 ClientSim EditorOnly cleanup timing fix](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [停用 ClientSim networking reset fix](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [停用 ClientSim player storage save gate](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [停用 Disable UdonBehaviour OnDisable in teardown](./Hook-Disable-Udon-Behaviour-On-Disable-Outside-Playmode.md)
- [停用 World build flag on Build and Reload](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [停用 Speed up UdonSharp upgrades](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [停用 Suppress Udon console spam](./Hook-Suppress-Udon-Console-Spam.md)
- [停用 UdonSharp script creation path fix](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [停用 UdonSharp inspector first-draw fix](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [停用 Udon serialization null crash fix](./Hook-Value-Cannot-Be-Null-Fix.md)

#### 鉤子 · Unity 編輯器 (`hook-unity`)

- [停用 Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [停用 Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [停用 Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [停用 Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [停用 Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [停用 Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)
- [停用 Skip postprocessors for VRCFury writes](./Hook-Skip-Asset-Postprocessors-For-Vrcf-Asset-Writes.md)

#### 鉤子 · VRCFury 建置 (`hook-build`)

- [停用 Prefab fix before SDK clone](./Hook-Prefab-Fix.md)
- [停用 Run preprocessors only once](./Hook-Run-Preprocessors-Only-Once-Patch.md)
- [停用 Log avatar preprocessor timings](./Hook-Log-Avatar-Preprocessors.md)
- [停用 Prevent debug component deletion](./Hook-Prevent-Component-Deletion.md)
- [停用 Upload-finish callback cleanup](./Hook-When-Blueprint-ID-Ready.md)
