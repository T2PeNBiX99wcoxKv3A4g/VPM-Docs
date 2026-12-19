# 概觀

> **免責聲明：** Modular Avatar Extensions（MAEX）是一個從零開始開發的獨立非官方套件。MAEX 專案與 Modular Avatar（MA）專案完全獨立且無關；MAEX 不是 Modular Avatar 的官方套件，與 Modular Avatar 專案及其作者沒有任何關聯或背書關係。


Modular Avatar Extensions 為 Modular Avatar 虛擬形象工作流程新增額外元件與一個狀態機行為。大多數元件是僅限編輯器的輔助工具，會轉換成標準 VRChat 元件或在建置虛擬形象時套用，然後從建置後的虛擬形象中移除。

這些元件可從 **Add Component** 中的 **Modular Avatar EX** 選單取得。每個元件都有各自的頁面；下表依其影響的範圍連結它們。

## 包含內容

| 領域 | 元件 |
| --- | --- |
| Transform 與階層 | [Transform Lock](./Transform-Lock.md)、[Transform Follower](./Transform-Follower.md)、[Move To Root](./Move-To-Root.md)、[Move To Root Of Reference](./Move-To-Root-Of-Reference.md)、[New Name](./New-Name.md)、[View Position](./View-Position.md)、[World Scale](./World-Scale.md)、[Layer Index Control](./Layer-Index-Control.md)、[MMD Layer Fix](./MMD-Layer-Fix.md) |
| 反應式物件 | [Param-Only Object](./Param-Only-Object.md)、[Local Only Object](./Local-Only-Object.md)、[Friends-Only Object](./Friends-Only-Object.md)、[Preview Mode-Only Object](./Preview-Mode-Only-Object.md)、[Turn On In Build](./Turn-On-In-Build.md)、[Turn Off In Build](./Turn-Off-In-Build.md)、[Editor Only](./Editor-Only.md)、[Constraint Disabler](./Constraint-Disabler.md)（已棄用） |
| 約束 | [Parent Constraint](./Parent-Constraint.md)、[Position Constraint](./Position-Constraint.md)、[Rotation Constraint](./Rotation-Constraint.md)、[Scale Constraint](./Scale-Constraint.md)、[Aim Constraint](./Aim-Constraint.md)、[Look At Constraint](./Look-At-Constraint.md) |
| 動態 | [Phys Bone](./Phys-Bone.md)、[Phys Bone Collider](./Phys-Bone-Collider.md)、[Contact Sender](./Contact-Sender.md)、[Contact Receiver](./Contact-Receiver.md)、[Phys Bone Root Transform Path](./Phys-Bone-Root-Transform-Path.md)（已棄用）、[Phys Bone Collider Root Transform Path](./Phys-Bone-Collider-Root-Transform-Path.md)（已棄用）、[Contact Sender Root Transform Path](./Contact-Sender-Root-Transform-Path.md)（已棄用）、[Contact Receiver Root Transform Path](./Contact-Receiver-Root-Transform-Path.md)（已棄用） |
| 虛擬形象與算繪 | [Head Chop](./Head-Chop.md)、[Change Material In Build](./Change-Material-In-Build.md)（已棄用）、[d4rk Avatar Optimizer Exclude](./D4Rk-Avatar-Optimizer-Exclude.md) |
| 圖示產生器 | [Icon Generator](./Icon-Generator.md)、[Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)、[Icon Generator Target](./Icon-Generator-Target.md)、[Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md) |

## 元件如何運作

- **編輯器輔助工具**：Transform Lock、Transform Follower 與 Icon Generator 工具等元件在編輯器中運作，不會建立執行階段元件。
- **建置時期包裝器**：約束、Phys Bone、Contact、Head Chop 與類 HeadChop 包裝器會在 NDMF／Modular Avatar 建置期間轉換成 VRChat 元件。
- **建置時期變更**：反應式物件元件與建置狀態元件（Turn On／Turn Off、New Name、Move To Root、Change Material（已棄用）等等）會在虛擬形象建置時修改它。
- **清理**：MAEX 元件預設會從建置後的虛擬形象中移除。`AvatarMaexComponent` 上的 `DontDestroyOnBuild` 選項可在需要時保留元件。

此套件使用 Modular Avatar 的 NDMF 建置管線（`io.github.ykysnk.ModularAvatarExtensions`）。部分功能也需要 VRChat SDK：僅限虛擬形象的功能以 VRChat Avatars SDK 定義保護，而 PhysBone／Contact／Head Chop 轉換則需要 VRChat SDK 基礎套件。

## 使用需求

- Unity 2022.3 或更新版本。
- Modular Avatar（`nadena.dev.modular-avatar`），提供 NDMF。
- VRChat SDK（`com.vrchat.base` 與 `com.vrchat.avatars`），用於虛擬形象功能與 VRChat 元件轉換。
- 建議使用 ALCOM 或 VPM CLI 等 VPM 用戶端進行安裝。

## 相依套件

| 套件 | 原因 |
| --- | --- |
| `nadena.dev.modular-avatar` | 用於轉換並套用 MAEX 元件的 Modular Avatar 與 NDMF 建置管線。 |
| `io.github.ykysnk.utils` | 反射、編輯器輔助工具與共用修補程式工具。 |
| `io.github.ykysnk.localization` | 本地化的檢視器標籤、訊息與語言選擇器。 |
