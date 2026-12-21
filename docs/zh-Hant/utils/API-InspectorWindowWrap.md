# InspectorWindowWrap

`io.github.ykysnk.utils.Editor` · `public static class InspectorWindowWrap`

對 `UnityEditor.InspectorWindow` 內部部分的反射包裝。Unity 並未公開在自訂編輯器對照表變更後，重新整理所有開啟中 Inspector 的方法。

## RefreshInspectors

```csharp
public static void RefreshInspectors()
```

強制每個開啟中的 Inspector 視窗重建其編輯器並重繪編輯器檢視。在可用時使用 Unity 內部的 `InspectorWindow.RefreshInspectors`，若內部方法無法使用，則退回為重建共用的編輯器追蹤器。

```csharp
InspectorWindowWrap.RefreshInspectors();
```
