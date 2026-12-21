# CustomEditorAttributesWrap

`io.github.ykysnk.utils.Editor` — `public static class CustomEditorAttributesWrap`

Reflection wrapper over Unity's internal `UnityEditor.CustomEditorAttributes` table, used when a package needs to
rebuild or query which custom editor Unity selects for a type.

## TryRebuild

```csharp
public static bool TryRebuild()
```

Rebuilds Unity's custom editor lookup table. Useful after a package registers or removes a custom editor entry at
runtime. Returns `true` when the table was rebuilt and `false` when the internal API is unavailable.

```csharp
CustomEditorAttributesWrap.TryRebuild();
```

## FindCustomEditorTypeByType

```csharp
public static Type? FindCustomEditorTypeByType(Type objectType, bool multiEdit)
```

Resolves the custom editor type Unity would use for an inspected object type. Returns the editor type, or `null` when
none is found or the internal API is unavailable.

```csharp
var editorType = CustomEditorAttributesWrap.FindCustomEditorTypeByType(typeof(Transform), false);
```
