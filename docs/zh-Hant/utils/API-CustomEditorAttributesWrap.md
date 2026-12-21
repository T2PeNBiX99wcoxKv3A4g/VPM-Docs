# CustomEditorAttributesWrap

`io.github.ykysnk.utils.Editor` · `public static class CustomEditorAttributesWrap`

對 Unity 內部 `UnityEditor.CustomEditorAttributes` 對照表的反射包裝，用於套件需要重建，或查詢 Unity 為某類型選擇哪個自訂編輯器的情況。

## TryRebuild

```csharp
public static bool TryRebuild()
```

重建 Unity 的自訂編輯器查閱對照表。適合在套件於執行階段註冊或移除自訂編輯器項目之後使用。對照表重建成功時傳回 `true`，內部 API 無法使用時傳回 `false`。

```csharp
CustomEditorAttributesWrap.TryRebuild();
```

## FindCustomEditorTypeByType

```csharp
public static Type? FindCustomEditorTypeByType(Type objectType, bool multiEdit)
```

解析 Unity 會為受檢視的物件類型使用的自訂編輯器類型。傳回該編輯器類型；找不到，或內部 API 無法使用時傳回 `null`。

```csharp
var editorType = CustomEditorAttributesWrap.FindCustomEditorTypeByType(typeof(Transform), false);
```
