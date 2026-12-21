# 安裝

套件以 VPM 套件形式發佈：`io.github.ykysnk.localization`。可用 ALCOM、VPM CLI 加入，或把儲存庫加入專案的 VPM 清單。

它相依於 `io.github.ykysnk.utils`，由 VPM 自動解析。

## 建立語言資產

1. 透過 **Assets &gt; Create &gt; Localization &gt; Basic Localization** 建立資產。
2. 把 **Localization ID** 設為套件使用的 ID，例如 `io.github.ykysnk.localization`。
3. 以語言 ID 命名檔案：`en-US`、`ja-JP`、`zh-Hant`……
4. 在 **Display Name** 填入語言選擇器顯示的名稱，例如 `English` 或 `日本語`。

同一個套件的每種語言都使用相同的 ID，並與其他資產放在一起，通常是在 `Editor/Localization` 資料夾。

> 檔名就是語言 ID。重新命名資產會改變它代表的語言，請保持穩定。

## 新增翻譯

在檢視器中按下翻譯清單的 **+**，然後填入下方欄位。檢視器本身由這個套件翻譯，因此你看到的標籤會跟著所選語言改變；欄位名稱則對應
`BasicTranslate` 中的名稱。

| 欄位            | 意義                                           |
|-----------------|------------------------------------------------|
| `key`           | 程式碼查詢的鍵，例如 `label.my_window.title`。 |
| `translate`     | 這個語言顯示的文字。                           |
| `useTooltip`    | 這筆項目是否同時儲存工具提示。                 |
| `tooltipSuffix` | 工具提示鍵的後綴，預設為 `:tooltip`。          |
| `tooltip`       | 工具提示的文字。                               |

`en-US` 資產應包含所有套件專屬的鍵：它是其他語言的後備來源，也是 `unity:` 項目的原始文字。共用 UI 鍵不必複製到每個套件中，請參閱下方的內建共用資產。

## 內建共用資產

Localization 套件本身附帶四份 `io.github.ykysnk.localization.common` 資產。查詢會在套件自身資產之後後備到它們，使用呼叫端套件所選（或自動解析）的語言，再使用 `en-US`。它們提供 `label.language`、`label.language_auto` 以及 `label.common.*` 訊息（確定、取消、套用、儲存、複製、貼上、載入中……等）。不要建立每個套件各自的 `.common` ID；若要覆寫共用鍵，在自己的資產中加入同名鍵即可。

## 連接套件

在想使用翻譯的套件編輯器程式集中，宣告一次 ID：

```csharp
using io.github.ykysnk.Localization.Editor;

[assembly: LocalizationPackage("com.example.my-package")]
```

接著在繫結之前先在地化 UI：

```csharp
var tree = uxml.CloneTree();
tree.UILocalize();          // replaces keys and keeps them up to date
tree.Bind(serializedObject);
rootVisualElement.Add(tree);
```

鍵直接寫在 UXML 屬性裡，因此不需要其他動作：

```xml
<ui:Label text="label.my_window.title"/>
<ui:Button text="label.my_window.apply"/>
```

## 匯入與匯出

**Format conversion** 摺疊區可以把資產匯出成 JSON 或 PO 檔並放在資產旁邊，也能把兩者匯入回來。匯入會依鍵合併，且從不刪除項目，因此對翻譯工具產生的檔案執行也很安全。兩個匯入器都接受開頭帶或不帶 UTF-8 BOM 的檔案。

```json
{
  "label.my_window.title": "My window",
  "label.my_window.title:tooltip": "Opens the window"
}
```
