# 概觀

在地化功能把 VPM 套件的編輯器 UI 集中在同一處：每個標籤、按鈕和工具提示都是一個鍵，而每種語言都是一份資產，負責把這些鍵對應到文字。這個套件僅供編輯器使用，不會被帶進世界。

## 各部分的關係

| 部分                 | 內容                                                                                           |
|----------------------|------------------------------------------------------------------------------------------------|
| `BasicLocalization`  | 每種語言一份資產。檔名就是語言 ID（`en-US`、`ja-JP`），`displayName` 則是選擇器顯示的名稱。    |
| `BasicTranslate`     | 資產中的一筆項目：鍵、文字，以及可選的工具提示。                                               |
| 在地化 ID            | 把同一個套件的資產歸在一起，例如 `io.github.ykysnk.yky-toolkit`。每份語言資產都帶著相同的 ID。 |
| `LocalizationHelper` | 依 ID 查詢鍵，並在語言變更時讓 UI 元素保持最新。                                               |

套件在每個編輯器程式集中宣告一次 ID：

```csharp
[assembly: LocalizationPackage("io.github.ykysnk.yky-toolkit")]
```

之後擴充方法就知道該讀取哪些資產，不需要任何額外設定：

```csharp
label.text = "label.my_window.title".S();
```

## 語言選擇

選定的語言會以 ID 為單位存放在 `EditorPrefs` 的 `{localizationID}_Language` 下。預設值為 `auto`，它會根據系統 UI 語言與文字／地區在套件可用的語言中比對，比對失敗時後備到 `en-US`，再後備到第一個語言。切換語言會觸發一個事件，所有透過 `UILocalize` 在地化、或以 `UpdateRegister` 註冊的元素都會立即改寫，不需要重新開啟任何視窗。

## 後備機制

查詢時會先檢查套件自身的資產，再檢查內建的共用資產：

1. 套件所選（或自動解析）語言中的文字，
2. 套件自身 `en-US` 資產中的文字，
3. 使用同一個已解析語言在 `io.github.ykysnk.localization.common` 中的文字，
4. `io.github.ykysnk.localization.common` 中 `en-US` 的文字，
5. 呼叫端傳入的預設值，
6. 鍵本身。

內建共用資產位於 Localization 套件本身，提供 `label.language`、`label.language_auto` 與 `label.common.*`（確定、取消、儲存等）等共用 UI 鍵。各套件會自動後備到它們，也仍然可以在自己的資產中覆寫任何鍵。缺少項目時不會拋出任何例外，因此只翻譯了一半的套件仍然會顯示可讀的英文。

## Unity 自帶的字串

以 `unity:` 開頭的鍵不會由這個套件翻譯。它們存放的是 Unity 編輯器字串的英文原文，並會傳給 `L10n.Tr`，由 Unity
翻譯成編輯器語言。詳見 [Unity 鍵](./Unity-Keys.md)。
