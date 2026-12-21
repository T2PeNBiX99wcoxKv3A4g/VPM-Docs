# CustomEditorAttributesWrap

`io.github.ykysnk.utils.Editor` · `public static class CustomEditorAttributesWrap`

对 Unity 内部 `UnityEditor.CustomEditorAttributes` 表的反射包装，用于包需要重建或查询 Unity 为某个类型选择哪个自定义编辑器时。

## TryRebuild

```csharp
public static bool TryRebuild()
```

重建 Unity 的自定义编辑器查找表。在包于运行时注册或移除自定义编辑器项后很有用。表已重建时返回 `true`，内部 API 不可用时返回 `false`。

```csharp
CustomEditorAttributesWrap.TryRebuild();
```

## FindCustomEditorTypeByType

```csharp
public static Type? FindCustomEditorTypeByType(Type objectType, bool multiEdit)
```

解析 Unity 会为被检视对象类型使用的自定义编辑器类型。返回该编辑器类型；未找到或内部 API 不可用时返回 `null`。

```csharp
var editorType = CustomEditorAttributesWrap.FindCustomEditorTypeByType(typeof(Transform), false);
```
