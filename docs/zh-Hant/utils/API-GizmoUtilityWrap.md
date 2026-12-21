# GizmoUtilityWrap

`io.github.ykysnk.utils.Editor` · `public static class GizmoUtilityWrap`

讀取並變更 Unity 每個元件在場景檢視（Scene view）中的 Gizmo 圖示狀態。Unity 提供 `GizmoUtility.SetIconEnabled(Type, bool)`，但沒有公開的 getter；啟用旗標存放在該元件類型於內部 `UnityEditor.AnnotationUtility` 的標註（annotation）上，因此這個包裝會透過 `ReflectionUtils` 與 `Reflect` 讀取它。

只有 `MonoBehaviour` 元件類型具有指令碼標註。`TryGetGizmoIconEnabled` 在該類型不是 MonoBehaviour，或 Unity 內部標註 API 無法使用或已變更時，會傳回 `false`。

## TryGetGizmoIconEnabled

```csharp
public static bool TryGetGizmoIconEnabled(Type componentType, out bool enabled)
public static bool TryGetGizmoIconEnabled<T>(out bool enabled) where T : Component
```

讀取該元件類型在場景檢視中的 Gizmo 圖示是否啟用。找到標註狀態時傳回 `true` 並設定 `enabled`；無法讀取時傳回 `false`。

```csharp
if (GizmoUtilityWrap.TryGetGizmoIconEnabled<MyBehaviour>(out var enabled) && !enabled)
    Debug.Log("The Scene view icon is already hidden.");
```

## TrySetGizmoIconEnabled

```csharp
public static bool TrySetGizmoIconEnabled(Type componentType, bool enabled)
public static bool TrySetGizmoIconEnabled<T>(bool enabled) where T : Component
```

為該元件類型呼叫 `GizmoUtility.SetIconEnabled`。Unity 接受變更時傳回 `true`，擲回例外時傳回 `false`。

```csharp
GizmoUtilityWrap.TrySetGizmoIconEnabled<MyBehaviour>(false);
```
