# InspectorWindowWrap

`io.github.ykysnk.utils.Editor` · `public static class InspectorWindowWrap`

内部の `UnityEditor.InspectorWindow` の一部に対するリフレクションラッパーです。Unity は、カスタムエディターのテーブルが変わった後に開いているすべての Inspector を更新するメソッドを公開していません。

## RefreshInspectors

```csharp
public static void RefreshInspectors()
```

開いているすべての Inspector ウィンドウにエディターを再構築させ、エディタービューを再描画します。利用可能な場合は Unity の内部メソッド `InspectorWindow.RefreshInspectors` を使い、内部メソッドが利用できない場合は共有エディタートラッカーの再構築にフォールバックします。

```csharp
InspectorWindowWrap.RefreshInspectors();
```
