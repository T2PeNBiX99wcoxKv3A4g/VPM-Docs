# 偏好設定

在 Windows 開啟 **Edit &gt; Preferences &gt; UI Toolkit Patches**，或在 macOS 開啟 **Unity &gt; Preferences &gt; UI Toolkit Patches**。

![UI Toolkit Patches 偏好設定](/ui-toolkit-patches/preferences.png)

## 覆寫開關

| 設定 | 預設 | 效果 |
| --- | --- | --- |
| 覆寫 Animator 狀態機檢視器 | 開啟 | 顯示 [UI Toolkit Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md)。關閉以使用 Unity 原生檢視器。 |
| 覆寫 Prefab 覆寫視窗 | 開啟 | 顯示 [UI Toolkit Prefab 覆寫視窗](./Prefab-Overrides-Window.md)與 [Prefab 比較](./Prefab-Comparison.md)。關閉以使用 Unity 原生視窗。 |

每個開關會在繪製對應編輯器時檢查，因此變更會在下次開啟或重新整理該編輯器時生效。

## 語言

語言選擇器會變更套件選單項目與偏好設定標籤使用的語言。可用語言為：

- 英文（`en-US`）
- 日文（`ja-JP`）
- 簡體中文（`zh-CN`）
- 繁體中文（`zh-TW`）

選擇會按使用者與開關值一起儲存在 `EditorPrefs`：

| 鍵 | 類型 | 預設 |
| --- | --- | --- |
| `io.github.ykysnk.ui-toolkit-patches.override-state-machine-inspector` | bool | `true` |
| `io.github.ykysnk.ui-toolkit-patches.override-prefab-overrides-window` | bool | `true` |

選取的語言會由 `io.github.ykysnk.localization` 以套件的在地化 ID 儲存。
