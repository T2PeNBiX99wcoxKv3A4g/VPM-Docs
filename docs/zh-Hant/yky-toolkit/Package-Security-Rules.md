# 套件安全規則

YKY Toolkit 會在匯入前掃描 `.unitypackage` 的內容，而不執行任何套件程式碼。檢查由 JSON 規則驅動，因此不需變更
C# 掃描器就能檢視、擴充或取代偵測項目。

![套件安全規則視窗](/yky-toolkit/package-security-rules.png)

## 規則執行位置

掃描會在[套件匯入視窗](./Package-Import.md)中、匯入按鈕啟用前執行。規則會檢查封存檔路徑與中繼資料、指令碼與
文字內容、從二進位檔擷取的字串，以及二進位檔標頭。發現項目會附帶嚴重程度回報：

| 嚴重程度 | 對匯入的影響 |
|----------|--------------|
| `Info` | 僅顯示；不會封鎖。 |
| `Warning` | 顯示 **警告** 標籤；不會封鎖。 |
| `High` | 封鎖匯入，直到勾選 **仍要匯入（不建議）**；顯示 **風險** 標籤。 |
| `Critical` | 封鎖匯入，直到勾選 **仍要匯入（不建議）**；顯示 **風險** 標籤。 |

掃描是靜態模式與中繼資料檢查。乾淨的結果不能證明套件安全。

## 內建規則

套件在 `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/` 下內附 **52 條內建規則**。
這些規則一律會載入、不需要網路連線，且無法從專案視窗編輯。它們涵蓋：

| 群組 | 規則尋找的內容 | 範例 |
|------|----------------|------|
| 程式碼執行與載入 | 外部處理程序、Shell 工具、動態組件載入、執行階段程式碼產生。 | `cs.process-launch`、`cs.dynamic-assembly-load`、`cs.reflection-emit`、`shell-tool` |
| 原生程式碼 | P/Invoke 匯入、原生匯出、處理程序插入與按鍵擷取 API。 | `cs.native-import`、`cs.native-export`、`cs.dangerous-native-api`、`bin.dangerous-native-api` |
| 網路與資料外洩 | HTTP 用戶端、取得／下載／上傳呼叫、DNS 查詢、原始通訊端、接聽程式、內嵌瀏覽器、硬編碼遠端 URL、下載並執行的組合、Webhook／貼上／通道端點。 | `cs.network-client`、`cs.network-fetch`、`cs.raw-socket`、`cs.remote-endpoint`、`cs.download-and-execute`、`script.network-download`、`script.exfil-endpoint`、`bin.network-client` |
| 持續性與自動執行 | 登錄 Run 機碼、排程工作、服務、啟動資料夾、cron/systemd/LaunchAgents 與編輯器載入鉤子。 | `persistence-command`、`script.persistence-unix`、`cs.editor-auto-run` |
| 防禦規避與混淆 | AMSI/Defender/ETW 竄改、反偵錯、防火牆或陰影複本竄改、編碼命令、較長的 Base64 或位元組序列。 | `cs.anti-security`、`cs.anti-debugging`、`script.defense-evasion-command`、`script.powershell-encoded`、`cs.base64-decode`、`cs.obfuscated-bytes` |
| 憑證與密鑰 | 瀏覽器憑證、權杖、私密金鑰、錢包檔案、憑證傾印工具與 LSASS/SAM 傾印。 | `cs.credential-access`、`cs.credential-dumping` |
| 檔案類型與結構 | DLL、可執行檔、指令碼、啟用巨集的 Office 檔案、巢狀套件、git 鉤子、不安全路徑與無效的 PE/ELF/Mach-O/MSI 標頭。 | `file.dll-import`、`file.executable-import`、`file.high-risk-type`、`file.office-macro`、`file.nested-package`、`file.git-hook`、`file.invalid-pe`、`path.traversal` |
| 二進位字串 | 在編譯檔案中找到的 Shell 工具、持續性、安全性工具竄改、動態載入、網路上傳與遠端端點。 | `bin.shell-tool`、`bin.persistence`、`bin.anti-security`、`bin.dynamic-assembly`、`bin.network-upload`、`bin.remote-endpoint` |

完整規則檔案是確切模式與嚴重程度的參考。JSON 結構描述記載於下方以及套件中的 `Editor/SecurityRules/README.md`。

## 規則視窗

開啟 **Tools &gt; YKYToolkit &gt; Package Security Rules**，或使用[偏好設定](./Preferences.md)中的
**開啟規則視窗**。此視窗可管理專案規則與遠端連結。

### 遠端規則連結

- 輸入 `http` 或 `https` URL 並按下 **新增連結** 來儲存連結。連結會全域儲存，因此可在其他專案中使用；
  它們不會自動下載。
- **安裝 / 更新** 會從 URL 下載 JSON、驗證它，並僅將其寫入此專案下的
  `UserSettings/YKYToolkit/SecurityRules/`。安裝資訊會記錄在
  `UserSettings/YKYToolkit/PackageSecurityRules.installed.json`。
- **解除安裝** 會刪除已安裝的專案規則檔案與其安裝記錄。全域連結會保留。
- **移除連結** 會移除全域連結。先前已安裝的專案檔案會保留，並成為 **本機** 規則；若要移除該檔案，請在該規則的
  專案規則資料列上按 **刪除**（或重新加入連結並使用 **解除安裝**）。
- **重新整理** 會重新載入清單；**開啟規則資料夾** 會在需要時建立專案規則資料夾，並在作業系統的檔案管理員中
  顯示它。

### 專案規則

`<project>/UserSettings/YKYToolkit/SecurityRules/` 中的每個 `*.json` 檔案都會以專案規則載入。清單會顯示規則來源、
嚴重程度、標題、規則 ID、檔案名稱與來源 URL，檔案無效時也會附上錯誤訊息列。

| 來源 | 意義 |
|------|------|
| `Network` | 檔案被記錄為從仍列在遠端規則連結清單中的 URL 安裝。 |
| `Local` | 檔案位於專案規則資料夾中，但目前未登錄為網路下載。包括手動複製的檔案，以及連結移除後已安裝的檔案。 |
| `Legacy local` | 從較舊的合併規則檔 `UserSettings/YKYToolkit/PackageSecurityRules.json` 載入的規則。 |

具有 **本機** 或 **舊版本機** 來源的資料列會有 **刪除** 按鈕：

- 在 **本機** 資料列上按 **刪除** 會從 `UserSettings/YKYToolkit/SecurityRules/` 移除該規則的 JSON 檔案，並清除該檔案的所有
  安裝記錄。其他專案規則與全域遠端連結不受影響。
- 在 **舊版本機** 資料列上按 **刪除** 會從 `PackageSecurityRules.json` 移除該規則。當最後一條規則被移除，
  或舊版檔案無效且沒有可用的規則時，檔案本身會被刪除。
- 網路規則會在遠端規則連結中使用 **解除安裝** 移除；內建規則無法從專案中刪除。
- 若刪除失敗，原因會顯示在專案規則工具列下方，且不會刪除其他任何內容。

專案規則會覆寫具有相同 `id` 的內建或舊版規則。具有 `"disabled": true` 的規則會保留在磁碟上，但掃描器會略過它。
無效的規則檔案不會停止掃描；它們會以 **無效的規則檔案** 列出並附上原因。

## 規則格式

規則是 UTF-8 JSON 檔案，每個檔案一條規則，最大 1 MB。`schema` 為 `1`。

```json
{
  "schema": 1,
  "id": "cs.example-rule",
  "category": "Execution",
  "severity": "High",
  "title": "Example rule",
  "description": "Shown in the security check panel.",
  "disabled": false,
  "match": {
    "extensions": [".cs", ".csx"],
    "notExtensions": [".txt"],
    "pathRegex": "(^|/)Editor/",
    "fileNameRegex": "^Evil",
    "minBytes": 0,
    "maxBytes": 0,
    "conditions": [
      {
        "type": "regex",
        "scope": "text",
        "pattern": "Process\\.Start\\s*\\(",
        "ignoreCase": true,
        "stripComments": true
      }
    ]
  }
}
```

### 頂層欄位

| 欄位 | 說明 |
|------|------|
| `schema` | 必須為 `1`（缺少或為 `0` 時視為版本 1）。 |
| `id` | 唯一的規則 ID。專案規則會覆寫具有相同 ID 的內建或舊版規則。 |
| `category` | 顯示在發現項目中的自由格式分類，例如 `Execution`、`Network` 或 `Custom`。 |
| `severity` | `Info`、`Warning`、`High` 或 `Critical`。 |
| `title` / `description` | 顯示在發現項目中的文字；可以是純文字或本地化鍵。 |
| `titleKey` / `descriptionKey` | 本地化鍵；存在時優先於 `title` / `description`。 |
| `disabled` | 選用；`true` 會保留檔案但略過規則。 |
| `match` | 必填物件，描述哪些檔案與內容會觸發規則。 |

### 比對中繼資料

全部皆為選用，除非另有註明，否則以 AND 組合：

| 欄位 | 說明 |
|------|------|
| `extensions` | 允許的副檔名，可有或沒有開頭的點（`".cs"` 或 `"cs"`）。省略或留空表示任何副檔名；`"*"` 為萬用字元。 |
| `notExtensions` | 要排除的副檔名。 |
| `pathRegex` | 以正規化套件路徑測試的 .NET 正規表達式。 |
| `fileNameRegex` | 僅以檔案名稱測試的 .NET 正規表達式。 |
| `minBytes` / `maxBytes` | 以位元組為單位的檔案大小界限；`0` 表示無界限。 |

### 條件

`match.conditions` 是選用的。省略或留空時，規則是純中繼資料規則，會為每個符合的檔案回報一次。
存在條件時，**所有** 條件都必須符合，規則才會觸發。

#### 正規表達式條件

```json
{
  "type": "regex",
  "scope": "text",
  "pattern": "DownloadString|WebClient",
  "ignoreCase": true,
  "multiline": false,
  "dotAll": false,
  "stripComments": true,
  "wholeText": false,
  "negate": false
}
```

- `scope`：`text`（預設）會將檔案讀取為 UTF-8 文字；`strings` 會先從二進位檔擷取 ASCII 與 UTF-16LE 字串。
- `ignoreCase`、`multiline`、`dotAll`：標準 .NET 正規表達式選項。
- `stripComments`：對 `.cs` 與 `.csx` 會在比對前移除 C# 註解。
- `wholeText`：`false`（預設）會逐行比對並回報每個符合的行；`true` 會將整段文字比對一次。使用 multiline/dotAll
  或模式包含換行時也會切換為整段文字比對。
- `negate`：`true` 會在 **未** 找到模式時通過。

#### 十六進位條件

```json
{
  "type": "hex",
  "hex": "4D 5A",
  "offset": 0,
  "anywhere": false,
  "negate": false
}
```

- `hex`：十六進位位元組；接受空格、`:`、`-`、`_` 與開頭的 `0x`。
- `offset`：當 `anywhere` 為 `false` 時使用的位元組位移（預設 `0`）。
- `anywhere`：`true` 會搜尋整個檔案中的位元組。
- `negate`：`true` 會在位元組 **不存在** 時通過，無效的 PE/ELF/Mach-O/MSI 標頭規則即使用此設定。

## 規則檔案位置

| 位置 | 用途 |
|------|------|
| `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/*.json` | 套件內附的內建規則。 |
| `<project>/UserSettings/YKYToolkit/SecurityRules/*.json` | 專案規則，包含本機檔案與已安裝的網路下載。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.installed.json` | 網路下載規則的安裝記錄；僅為中繼資料。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.json` | 舊版合併規則檔，基於相容性仍會以 `Legacy local` 規則載入。 |

專案的 `UserSettings/` 資料夾是本機專案狀態；通常會被版本控制忽略。
