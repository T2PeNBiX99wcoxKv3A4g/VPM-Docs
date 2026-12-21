# 禁用分離描述符 BlendShape 邏輯

**禁用分離描述符 BlendShape 邏輯** 是 VRCFury Disabler **控制器與動畫** 卡片中的一個開關。它預設關閉，依使用者儲存在 `EditorPrefs` 中，並以可選的 Harmony 修補形式作用於 VRCFury。

## VRCFury 原本的行為

如果 Avatar 描述符會驅動某些 BlendShape（例如嘴型、眨眼、脣形同步），而 VRCFury 開關也要驅動同一批 BlendShape，VRCFury 會複製網格並建立 VF_Animated_* BlendShape，讓兩邊互不衝突。

## 開啟開關後的行為

不會複製網格，也不會建立 VF_Animated_*。

`Editor/Patches/SeparateDescriptorBlendshapesPatch.cs`（`SeparateDescriptorBlendshapesPatch.SkipSeparateDescriptorBlendshapes`）作用於 `VF.Service.SeparateDescriptorBlendshapesService.Apply`。Harmony 前綴回傳 `false`，完全略過原本的 VRCFury 方法。 共用的 `Loader` 會在設定變更時套用修補；關閉開關會移除修補並恢復 VRCFury 的原本行為。

當開關關閉（預設）時，不會套用這些修補，VRCFury 維持上述原本行為。

## 影響與風險

驅動描述符 BlendShape 的開關可能失效或與 SDK 的嘴型／眨眼系統衝突；雖然網格數量較少，但只有沒有任何開關驅動這些 BlendShape 時才安全。

## 適用時機

此卡片涵蓋 VRCFury 對控制器、參數、混合樹與選單的改寫方式。建置出的控制器或同步開銷可能與原生 VRCFury 不同。

- 當原本行為對你的 Avatar 或工作流程造成具體問題、上述開啟後的行為可以解決該問題，且你能接受本頁描述的影響時再開啟。
- 一般 VRCFury 建置請保持關閉；若出現所述影響請重新關閉。關閉後會恢復 VRCFury 的原本行為（需要重新載入腳本的開關於重載後生效）。

## 技術細節

| 項目 | 內容 |
| --- | --- |
| 開關 ID | `separate_descriptor_blendshapes` / `io.github.ykysnk.vrcfury-disabler.separate_descriptor_blendshapes` |
| UI 卡片 | 控制器與動畫 (`controllers`) |
| 預設狀態 | 關閉 |
| 重新載入腳本 | 不需要 |
| 修補檔案 | `Editor/Patches/SeparateDescriptorBlendshapesPatch.cs` |
| 修補類別 | `SeparateDescriptorBlendshapesPatch.SkipSeparateDescriptorBlendshapes` |
| 目標 VRCFury 類別與方法 | `VF.Service.SeparateDescriptorBlendshapesService.Apply` |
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
- [禁用填補空動作邏輯](./Fix-Empty-Motion.md)
- [禁用解決 Action 衝突邏輯](./Action-Conflict-Resolver.md)
- [禁用解決追蹤衝突邏輯](./Tracking-Conflict-Resolver.md)
- [禁用選單排序與清理邏輯](./Finalize-Menu.md)

相關頁面：[概述](./Overview.md) · [介面](./Interface.md) · [重新載入](./Reloading.md)
