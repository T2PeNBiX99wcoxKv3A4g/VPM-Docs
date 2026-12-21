# InspectorWindowWrap

`io.github.ykysnk.utils.Editor` · `public static class InspectorWindowWrap`

对 `UnityEditor.InspectorWindow` 内部部分的反射包装。Unity 未公开在自定义编辑器表发生变化后刷新所有打开的 Inspector 的方法。

## RefreshInspectors

```csharp
public static void RefreshInspectors()
```

强制每个打开的 Inspector 窗口重建其编辑器并重绘编辑器视图。在可用时使用 Unity 内部的 `InspectorWindow.RefreshInspectors`，当该内部方法不可用时回退到重建共享的编辑器跟踪器。

```csharp
InspectorWindowWrap.RefreshInspectors();
```
