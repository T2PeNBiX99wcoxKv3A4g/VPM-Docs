# Turn On In Build

**MAEX Turn On In Build** は、アバターのビルド中にその GameObject をアクティブ化します。

**Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build** から追加します。

![MAEX Turn On In Build インスペクター](/modular-avatar-extensions/turn-on-in-build.png)

**Settings** の下:

| フィールド | 既定値 | 説明 |
|-------|---------|-------------|
| **Is Early** | オフ | Modular Avatar が実行される前の Generating フェーズで変更を適用します。 |
| **Preview** | オン | エディターでも変更を適用します。 |

情報ボックスは *「このオブジェクトはアバタービルド処理で有効になります。」* と表示します。

**エディターでの動作**

**Turn On or Off** NDMF プレビューは、レンダラーからアバタールートまで上にたどって各レンダラーの表示状態を計算します。各オブジェクトで設定されたアクティブ状態から始め、**Preview** がオンの **Turn Off In Build** を適用してから、**Preview** がオンの **Turn On In Build** を適用します。したがって、同じオブジェクトではオンがオフに勝ちます。無効な祖先はその下のすべてを隠したままです。影響を受けるのは `MeshRenderer` と `SkinnedMeshRenderer` のプロキシのみで、シーンオブジェクトは変更されず、**Preview** がオフのコンポーネントは無視されます。

**ビルド時の動作**

両方の turn-in-build コンポーネントは、GameObject のアクティブ状態を設定する 2 つのパスで処理されます:

- **Is Early** がオン: Modular Avatar がアバターのアクティブ状態を読み取る前の **Generating** フェーズの `TurnInBuildEarlyPass`。
- **Is Early** がオフ: Modular Avatar が実行された後の **Transforming** フェーズの `TurnInBuildDelayPass`。

各パスは非アクティブなオブジェクトも含め、アバタールートの下のコンポーネントを検索します。パス内では **Turn Off** コンポーネントが先に、**Turn On** コンポーネントが 2 番目に適用されるため、両方を持つオブジェクトはアクティブになります。GameObject は現在の状態が異なる場合にのみ変更されます。パスは VRChat アバターだけでなく、すべてのプラットフォームで実行されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
