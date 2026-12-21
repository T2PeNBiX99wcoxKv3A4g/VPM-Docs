# CustomEditorAttributesWrap

`io.github.ykysnk.utils.Editor` · `public static class CustomEditorAttributesWrap`

Unity の内部テーブル `UnityEditor.CustomEditorAttributes` へのリフレクションラッパーで、型に対して Unity が選択するカスタムエディターを再構築したり問い合わせたりする必要があるときに使います。

## TryRebuild

```csharp
public static bool TryRebuild()
```

Unity のカスタムエディター参照テーブルを再構築します。パッケージが実行時にカスタムエディターのエントリを登録または削除した後に便利です。テーブルを再構築できた場合は `true`、内部 API が利用できない場合は `false` を返します。

```csharp
CustomEditorAttributesWrap.TryRebuild();
```

## FindCustomEditorTypeByType

```csharp
public static Type? FindCustomEditorTypeByType(Type objectType, bool multiEdit)
```

Inspector で表示するオブジェクト型に対して Unity が使用するカスタムエディター型を解決します。エディター型を返し、見つからない場合や内部 API が利用できない場合は `null` を返します。

```csharp
var editorType = CustomEditorAttributesWrap.FindCustomEditorTypeByType(typeof(Transform), false);
```
