# 概觀

Modular Avatar Extensions 為 Modular Avatar 虛擬形象工作流程新增額外元件與一個狀態機行為。大多數元件是僅限編輯器的輔助工具，會轉換成標準 VRChat 元件或在建置虛擬形象時套用，然後從建置後的虛擬形象中移除。

這些元件可從 **Add Component** 中的 **Modular Avatar EX** 選單取得。下方頁面依其影響的範圍分組。

## 包含內容

| 領域 | 元件 | 頁面 |
| --- | --- | --- |
| Transform 與階層 | Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control、MMD Layer Fix | [Transform 與階層](./Transform-and-Hierarchy.md) |
| 反應式物件 | Param-Only Object、Local Only Object、Friends-Only Object、Preview Mode-Only Object、Turn On In Build、Turn Off In Build、Editor Only、Constraint Disabler | [反應式物件](./Reactive-Objects.md) |
| 約束 | Parent Constraint、Position Constraint、Rotation Constraint、Scale Constraint、Aim Constraint、Look At Constraint | [約束](./Constraints.md) |
| 動態 | Phys Bone、Phys Bone Collider、Phys Bone Root Transform Path、Phys Bone Collider Root Transform Path、Contact Sender、Contact Receiver、Contact Sender Root Transform Path、Contact Receiver Root Transform Path | [動態](./Dynamics.md) |
| 虛擬形象與算繪 | Head Chop、Change Material In Build、GPU Instancing、d4rk Avatar Optimizer Exclude | [虛擬形象與算繪](./Avatar-and-Rendering.md) |
| 圖示 | Icon Generator、Icon Generator Of Reference、Icon Generator Target、Extra Data - With Shape Key | [圖示產生器](./Icons.md) |

## 元件如何運作

- **編輯器輔助工具**：Transform Lock、Transform Follower 與 Icon Generator 工具等元件在編輯器中運作，不會建立執行階段元件。
- **建置時期包裝器**：約束、Phys Bone、Contact、Head Chop 與類 HeadChop 包裝器會在 NDMF／Modular Avatar 建置期間轉換成 VRChat 元件。
- **建置時期變更**：反應式物件元件與建置狀態元件（Turn On／Turn Off、New Name、Move To Root、Change Material、GPU Instancing 等等）會在虛擬形象建置時修改它。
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
