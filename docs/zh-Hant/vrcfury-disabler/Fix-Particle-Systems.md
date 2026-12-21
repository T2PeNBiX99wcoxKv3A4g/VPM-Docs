# 禁用修正粒子系統邏輯

**禁用修正粒子系統邏輯** 是 VRCFury Disabler **選單、資源與物理** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會調整 ParticleSystem 的停止動作，並關閉 TrailRenderer 自動銷毀，讓粒子與拖尾在 VRChat 中正確停止與清理，不會太早被銷毀。

## 開啟開關後的行為

這些粒子與拖尾設定會保持你原本的樣子。

`Editor/Patches/FixParticleSystemsPatch.cs`（`FixParticleSystemsPatch.SkipFixParticleSystems`）作用於 `VF.Service.ParticleSystemFixService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

粒子可能卡住、異常消失或持續播放，拖尾也可能在 VRChat 使用前就被銷毀；只有你的粒子／拖尾設定已經自行處理這些情況時才建議勾選。

## 適用時機

此卡片涵蓋 VRCFury 在建置後的 Avatar 或場景中處理的選單、貼圖、音訊、物理、除錯輔助與 SPS 選單處理。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_particle_systems` / `io.github.ykysnk.vrcfury-disabler.fix_particle_systems` |
| UI 卡片 | 選單、資源與物理 (`assets`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixParticleSystemsPatch.cs` |
| 修補類別 | `FixParticleSystemsPatch.SkipFixParticleSystems` |
| 目標 VRCFury 類別與方法 | `VF.Service.ParticleSystemFixService.Apply` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用啟用 PhysBone 動畫邏輯](./Fix-Animated-Physbones.md)
- [禁用修正 Avatar 音訊邏輯](./Fix-Audio.md)
- [禁用選單圖示最佳化邏輯](./Fix-Menu-Icon-Textures.md)
- [禁用修正 Mipmap Streaming 邏輯](./Fix-Mipmap-Streaming.md)
- [禁用新增除錯參數邏輯](./Add-Debug-Parameter.md)
- [禁用隱藏新增 Gizmo 邏輯](./Hide-Annoying-Gizmos.md)
- [禁用 SPS 選單搬移邏輯](./SPS-Menu-Move.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
