# 禁用填補空動作邏輯

**禁用填補空動作邏輯** 是 VRCFury Disabler **控制器與動畫** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

當 Write Defaults 關閉時，VRCFury 會向空白 FX 狀態插入極短的 noop 剪輯，確保進入該狀態時會重設動畫屬性，而不是保留上一個狀態的數值。

## 開啟開關後的行為

空白狀態會完全保持空白。

`Editor/Patches/FixEmptyMotionPatch.cs`（`FixEmptyMotionPatch.SkipFixEmptyMotion`）作用於 `VF.Service.FixEmptyMotionService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

在 Write Defaults 關閉時，進入空白狀態可能讓前一個姿勢、開關或材質數值卡住，直到其他狀態改變它們；如果你的開關依賴空白狀態來重設，請不要勾選。

## 適用時機

此卡片涵蓋 VRCFury 對控制器、參數、混合樹與選單的改寫方式。建置出的控制器或同步開銷可能與原生 VRCFury 不同。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `fix_empty_motion` / `io.github.ykysnk.vrcfury-disabler.fix_empty_motion` |
| UI 卡片 | 控制器與動畫 (`controllers`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/FixEmptyMotionPatch.cs` |
| 修補類別 | `FixEmptyMotionPatch.SkipFixEmptyMotion` |
| 目標 VRCFury 類別與方法 | `VF.Service.FixEmptyMotionService.Apply` |
| 修補類型 | 前綴略過 |

## 相關開關

同一卡片中的其他開關：

- [禁用取消同步 AAP 參數邏輯](./Unsync-AAP-Parameters.md)
- [禁用取消同步 VRChat 全域參數邏輯](./Unsync-VRC-Globals.md)
- [禁用拆分本地同步驅動器邏輯](./Local-Synced-Drivers.md)
- [禁用扁平化動畫樹邏輯](./Flatten-Trees.md)
- [禁用 Layer to Tree 最佳化邏輯](./Layer-To-Tree.md)
- [禁用加權 AAP 保護邏輯](./Fix-Partially-Weighted-Aaps.md)
- [禁用修正混合樹長度邏輯](./Fix-Tree-Length.md)
- [禁用分離描述符 BlendShape 邏輯](./Separate-Descriptor-Blendshapes.md)
- [禁用解決 Action 衝突邏輯](./Action-Conflict-Resolver.md)
- [禁用解決追蹤衝突邏輯](./Tracking-Conflict-Resolver.md)
- [禁用選單排序與清理邏輯](./Finalize-Menu.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
