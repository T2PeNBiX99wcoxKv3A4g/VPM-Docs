# InspectorWindowWrap

`io.github.ykysnk.utils.Editor` — `public static class InspectorWindowWrap`

Reflection wrapper over the internal part of `UnityEditor.InspectorWindow`. Unity does not expose the method that
refreshes every open Inspector after the custom editor table changes.

## RefreshInspectors

```csharp
public static void RefreshInspectors()
```

Forces every open Inspector window to rebuild its editors and repaints editor views. Uses Unity's internal
`InspectorWindow.RefreshInspectors` when available and falls back to rebuilding the shared editor tracker when the
internal method is unavailable.

```csharp
InspectorWindowWrap.RefreshInspectors();
```
