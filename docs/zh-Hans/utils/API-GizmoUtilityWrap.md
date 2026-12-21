# GizmoUtilityWrap

`io.github.ykysnk.utils.Editor` · `public static class GizmoUtilityWrap`

读取并更改 Unity 中每个组件在 Scene 视图中的 Gizmo 图标状态。Unity 公开了 `GizmoUtility.SetIconEnabled(Type, bool)`，但没有公开的 getter；启用标志存储在内部 `UnityEditor.AnnotationUtility` 针对该组件类型的标注上，因此此包装通过 `ReflectionUtils` 和 `Reflect` 读取它。

只有 `MonoBehaviour` 组件类型才有脚本标注。当类型不是 MonoBehaviour，或 Unity 的内部标注 API 不可用或已变更时，`TryGetGizmoIconEnabled` 返回 `false`。

## TryGetGizmoIconEnabled

```csharp
public static bool TryGetGizmoIconEnabled(Type componentType, out bool enabled)
public static bool TryGetGizmoIconEnabled<T>(out bool enabled) where T : Component
```

读取该组件类型在 Scene 视图中的 Gizmo 图标是否启用。找到标注状态时返回 `true` 并设置 `enabled`；无法读取时返回 `false`。

```csharp
if (GizmoUtilityWrap.TryGetGizmoIconEnabled<MyBehaviour>(out var enabled) && !enabled)
    Debug.Log("The Scene view icon is already hidden.");
```

## TrySetGizmoIconEnabled

```csharp
public static bool TrySetGizmoIconEnabled(Type componentType, bool enabled)
public static bool TrySetGizmoIconEnabled<T>(bool enabled) where T : Component
```

为该组件类型调用 `GizmoUtility.SetIconEnabled`。Unity 接受更改时返回 `true`，抛出异常时返回 `false`。

```csharp
GizmoUtilityWrap.TrySetGizmoIconEnabled<MyBehaviour>(false);
```
