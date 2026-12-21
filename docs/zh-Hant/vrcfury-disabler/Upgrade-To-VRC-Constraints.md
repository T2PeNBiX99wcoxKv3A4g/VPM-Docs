# 禁用升級到 VRCConstraint 邏輯

**禁用升級到 VRCConstraint 邏輯** 是 VRCFury Disabler **自動升級與鉤子** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

VRCFury 會自動把支援的 Unity 約束（Parent、Position、Rotation、Aim、LookAt）轉換成 VRCConstraints，以獲得較佳效能與 VRChat 相容性。

## 開啟開關後的行為

保留原本的 Unity 約束。

`Editor/Patches/UpgradeToVrcConstraintsPatch.cs`（`UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints`）作用於 `VF.Service.UpgradeToVrcConstraintsService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

Avatar 會繼續使用標準 Unity 約束，效能較差且無法使用 VRCConstraint 專屬功能，但原有行為通常會保留；之後需要 VRCConstraints 時請自行轉換。

## 適用時機

此卡片包含自動升級開關與 VRCFury 的編輯器鉤子。帶有紅色重新載入提示的開關需要重新載入腳本後生效。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `upgrade_to_vrc_constraints` / `io.github.ykysnk.vrcfury-disabler.upgrade_to_vrc_constraints` |
| UI 卡片 | 自動升級與鉤子 (`hooks`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/UpgradeToVrcConstraintsPatch.cs` |
| 修補類別 | `UpgradeToVrcConstraintsPatch.SkipUpgradeToVrcConstraints` |
| 目標 VRCFury 類別與方法 | `VF.Service.UpgradeToVrcConstraintsService.Apply` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用參數壓縮器邏輯](./Parameter-Compressor.md)
- [禁用 SPS 觸覺自動升級邏輯](./Auto-Upgrade-SPS.md)
- [禁用修正包圍盒邏輯](./Bounding-Box-Fix.md)
- [禁用修正描述符碰撞體邏輯](./Original-Contacts-Fix.md)
- [禁用清理暫存建置檔案邏輯](./Avatar-Preprocess-Cleanup.md)
- [禁用抑制 SDK 警告邏輯](./Suppress-SDK-Warnings.md)
- [禁用變更 Unity 設定邏輯](./Sane-Unity-Settings.md)
- [禁用變更播放模式設定邏輯](./Playmode-Settings.md)
- [禁用延後移除 EditorOnly 邏輯](./Keep-Editoronly-Longer.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
