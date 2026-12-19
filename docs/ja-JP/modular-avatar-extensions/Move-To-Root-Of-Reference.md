# MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** は、ビルド中に **Target** 参照で指定されたオブジェクトをアバタールートの直下へ移動します。アバター内のどこに配置してもかまわず、移動するのは参照されたオブジェクトです。

![MAEX Move To Root Of Reference インスペクター](/modular-avatar-extensions/move-to-root-of-reference.png)

インスペクターには **References** セクションがあり、以下を含みます:

- **Target**: 親をアバタールートへ移動させるオブジェクト。AvatarObjectReference のパスとして保存されます。
- **New Path**: `<avatar root name>/<target name>` の読み取り専用プレビュー（ターゲットが解決できない場合は `None`）。
- ターゲットが未設定の間は *「アバタールートへ移動するオブジェクトを選択してください。」*、ターゲットパスが設定されると *「このオブジェクトはアバタールートへ移動されます: '{0}'」* と表示され、参照パスを示すヘルプボックス。

ビルドステップは **Resolving** フェーズの `MoveToRootPass` の一部で、New Name の後、`AnimatorServicesContext` 内で実行されます。アバター内のすべての Move To Root Of Reference コンポーネント（非アクティブなものも含む）について:

- 参照パスが空または欠落している場合は **Invalid Reference Path** エラーを報告し、そのコンポーネントをスキップします。
- パスは `AvatarRootTransform.Find` を使ってアバタールートから検索されます。何も見つからない場合は **Reference Path Not Found** エラー（「パス '{0}' に何も見つかりません。」）が報告され、コンポーネントはスキップされます。
- それ以外の場合は、アニメーションパスリマッパー用に参照されたオブジェクトの現在の仮想パスが記録され、そのオブジェクトがアバタールートへ再ペアレントされます。

Move To Root と同様に、コンポーネントは PlatformFinish でビルドされたアバターから削除されます。参照は記録されたパスから解決されるため、参照はアバター内のオブジェクトを指したままにしてください。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
