# 概觀

UI Toolkit Patches 是僅限編輯器的 VPM 套件，會以 UI Toolkit 檢視取代選定的 Unity IMGUI 編輯器，同時保留 Unity 本身的資料、動作與後備機制。

設計用於 Unity 2022.3，並可與 Unity 原生編輯器並存：套件只覆寫繪製，因此套用、還原、復原與序列化仍由 Unity 處理。若修補遇到錯誤，會改為顯示原生 IMGUI 檢視。

## 包含內容

| 功能 | 作用 |
| --- | --- |
| [Animator 狀態機檢視器](./Animator-State-Machine-Inspector.md) | 以 UI Toolkit 行為清單、標題列動作與右鍵選單取代 `AnimatorStateMachine` 目標的檢視器。 |
| [Prefab 覆寫視窗](./Prefab-Overrides-Window.md) | 以 UI Toolkit 覆寫樹與 Revert／Apply 動作取代 Unity 的 Prefab Overrides 彈出視窗。 |
| [Prefab 比較](./Prefab-Comparison.md) | 以可捲動的 UI Toolkit 檢視取代覆寫比較彈出視窗，並在其中裝載 UI Toolkit 與 IMGUI 元件編輯器。 |
| [偏好設定](./Preferences.md) | 新增 **Preferences &gt; UI Toolkit Patches**，可停用各項覆寫並選擇 UI 語言。 |

完整的進入點、動作與 `EditorPrefs` 鍵請參見[功能一覽](./Features.md)。

## 需求

- Unity 2022.3 或更新版本。
- 僅限編輯器：套件新增編輯器檢視與修補，不會新增執行階段元件。
- 建議使用 ALCOM 或 VPM CLI 等 VPM 用戶端進行安裝。

## 相依套件

| 套件 | 原因 |
| --- | --- |
| `io.github.ykysnk.utils` | 修補使用的反射輔助工具、修補載入器基底類別與編輯器輔助工具。 |
| `io.github.ykysnk.localization` | 在地化的選單項目、偏好設定標籤與語言選擇器。 |
