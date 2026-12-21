# GizmoUtilityWrap

`io.github.ykysnk.utils.Editor` — `public static class GizmoUtilityWrap`

Reads and changes Unity's per-component Scene view gizmo icon state. Unity exposes
`GizmoUtility.SetIconEnabled(Type, bool)` but no public getter; the enabled flag is stored on the internal
`UnityEditor.AnnotationUtility` annotation for the component type, so this wrapper reads it through
`ReflectionUtils` and `Reflect`.

Only `MonoBehaviour` component types have a script annotation. `TryGetGizmoIconEnabled` returns `false` when the type
is not a MonoBehaviour or when Unity's internal annotation API is unavailable or changed.

## TryGetGizmoIconEnabled

```csharp
public static bool TryGetGizmoIconEnabled(Type componentType, out bool enabled)
public static bool TryGetGizmoIconEnabled<T>(out bool enabled) where T : Component
```

Reads whether the Scene view gizmo icon is enabled for the component type. Returns `true` and sets `enabled` when the
annotation state was found; returns `false` when it could not be read.

```csharp
if (GizmoUtilityWrap.TryGetGizmoIconEnabled<MyBehaviour>(out var enabled) && !enabled)
    Debug.Log("The Scene view icon is already hidden.");
```

## TrySetGizmoIconEnabled

```csharp
public static bool TrySetGizmoIconEnabled(Type componentType, bool enabled)
public static bool TrySetGizmoIconEnabled<T>(bool enabled) where T : Component
```

Calls `GizmoUtility.SetIconEnabled` for the component type. Returns `true` when Unity accepted the change and `false`
when it threw.

```csharp
GizmoUtilityWrap.TrySetGizmoIconEnabled<MyBehaviour>(false);
```
