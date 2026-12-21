# GizmoUtilityWrap

`io.github.ykysnk.utils.Editor` · `public static class GizmoUtilityWrap`

コンポーネントごとの Scene ビューのギズモアイコンの状態を読み取って変更します。Unity は `GizmoUtility.SetIconEnabled(Type, bool)` を公開していますが、取得用の公開メンバーはありません。有効フラグはコンポーネント型の内部 `UnityEditor.AnnotationUtility` アノテーションに保存されているため、このラッパーは `ReflectionUtils` と `Reflect` を通じて読み取ります。

スクリプトのアノテーションを持つのは `MonoBehaviour` コンポーネント型だけです。`TryGetGizmoIconEnabled` は、型が MonoBehaviour でない場合や、Unity の内部アノテーション API が利用できないか変更されている場合に `false` を返します。

## TryGetGizmoIconEnabled

```csharp
public static bool TryGetGizmoIconEnabled(Type componentType, out bool enabled)
public static bool TryGetGizmoIconEnabled<T>(out bool enabled) where T : Component
```

コンポーネント型の Scene ビューのギズモアイコンが有効かどうかを読み取ります。アノテーションの状態を取得できた場合は `true` を返して `enabled` を設定し、読み取れなかった場合は `false` を返します。

```csharp
if (GizmoUtilityWrap.TryGetGizmoIconEnabled<MyBehaviour>(out var enabled) && !enabled)
    Debug.Log("The Scene view icon is already hidden.");
```

## TrySetGizmoIconEnabled

```csharp
public static bool TrySetGizmoIconEnabled(Type componentType, bool enabled)
public static bool TrySetGizmoIconEnabled<T>(bool enabled) where T : Component
```

コンポーネント型に対して `GizmoUtility.SetIconEnabled` を呼び出します。Unity が変更を受け入れた場合は `true`、例外を投げた場合は `false` を返します。

```csharp
GizmoUtilityWrap.TrySetGizmoIconEnabled<MyBehaviour>(false);
```
