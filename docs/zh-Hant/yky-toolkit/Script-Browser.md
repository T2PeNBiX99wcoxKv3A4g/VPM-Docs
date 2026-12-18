# 指令碼瀏覽器

**指令碼瀏覽器** 會掃描專案中的 C# 指令碼，在資料夾樹與詳細資料窗格中顯示，並讓你不用離開視窗就能搜尋中繼資料與原始碼。

從 **Tools &gt; YKYToolkit &gt; Script Browser** 開啟。

![指令碼瀏覽器視窗](/yky-toolkit/script-browser.png)

## 來源與範圍

**指令碼瀏覽器** 掃描 `Assets/` 與 `Packages/` 下的所有 `.cs` 指令碼，包含本機套件與內嵌套件。透過 Package Manager 安裝的登錄套件，指令碼會從解析後的套件快取讀取，並對應到 Unity 的 `Packages/<name>/...` 資產路徑。

`Assets/` 與 `Packages/` 嚴格分開：

- **範圍** 下拉選單可在 **Assets**、**Packages** 與 **Both** 之間切換。
- 資料夾樹一律有獨立的 **All Assets** 與 **All Packages** 根節點。選擇 **Both** 時會額外顯示 **All Sources** 合併根節點。
- 目錄列會顯示遞迴指令碼數與總行數。
- 指令碼列與詳細資料窗格會顯示來源標籤、路徑與數量。
- 標題列會分別顯示 Assets、Packages 與合計數量。
- 結果列會顯示目前顯示 / 總數指令碼數，以及 Assets 數量與 Packages 數量。

## 瀏覽與操作

- 點擊資料夾會把清單篩選到該子樹。
- 點擊指令碼會顯示其詳細資料。
- 雙擊指令碼或按下 **開啟** 會在指令碼編輯器中開啟它。
- **Ping** 會在 Project 視窗中選取並顯示該指令碼。
- **複製路徑** 會複製指令碼路徑；**複製摘要** 會複製所選指令碼的詳細資料。
- **重新掃描** 會以可取消的進度列重新整理全部內容。

### 搜尋

搜尋框會直接篩選已快取的資料，不會重新掃描。比對範圍包含檔案名稱、路徑、命名空間、型別與基底型別、屬性、MenuItem 路徑、產生的摘要、方法、using、`#if` 定義以及原始碼內容。以空白分隔的詞彙會以 AND 組合，所有詞彙都必須符合。原始碼符合時，詳細資料窗格會顯示行號與符合行的預覽。**清除** 會重設搜尋。

## 分析

瀏覽器會從每個指令碼擷取：

- 命名空間、using 與前置處理器定義。
- 型別（類別、結構、介面、列舉與記錄）及其基底型別與屬性。
- XML 文件註解或前導註解摘要。
- `MenuItem` 命令。
- `CustomEditor` 與 `CustomPropertyDrawer` 目標。
- public 與 protected 方法。

每個指令碼都會分類為一種類型：EditorWindow、Editor、PropertyDrawer、AssetPostprocessor、UdonSharpBehaviour、StateMachineBehaviour、MonoBehaviour、ScriptableObject、ScriptableSingleton、Editor Utility、Static Class、Interface、Struct、Enum、Record、Delegate、Class 或 Unknown。

**用途** 是自動產生的簡短摘要。文件摘要有意義時會直接使用；否則會依類型、基底型別、屬性、選單項目與主要方法以啟發式規則產生。沒有解析出任何型別的檔案則以檔案名稱、using 與行數描述。

詳細資料窗格顯示：

| 欄位 | 內容 |
|------|------|
| 路徑 | 指令碼的資產路徑。 |
| 來源 | 與指令碼來源標籤一致的 Assets 或 Packages。 |
| 組件 | 最近的 `.asmdef` 組件。 |
| 行數 | 檔案的行數。 |
| 命名空間 | 宣告的命名空間（如有）。 |
| 類型 | 偵測到的指令碼類型。 |
| 型別 | 解析出的型別與其基底型別。 |
| 屬性 | 解析出的型別上的屬性。 |
| 選單項目 | `MenuItem` 路徑及其命令。 |
| public 方法 | public 與 protected 方法的數量與名稱。 |
| using | 命名空間匯入。 |
| 前置處理器定義 | 檔案中使用的 `#if` 符號。 |
| 用途 | 自動產生的摘要。 |
| 原始碼符合 | 指令碼在原始碼中符合搜尋時的行號與符合行。 |

大型檔案與非 ASCII 檔案也能妥善處理。二進位檔案或過大的檔案會被略過，並在掃描結果中計入略過數量。
