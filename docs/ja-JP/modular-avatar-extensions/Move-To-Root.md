# MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** は、アバターのビルド中に、コンポーネントを持つオブジェクトをアバタールートの直下へ移動します。編集可能なフィールドはありません。

![MAEX Move To Root インスペクター](/modular-avatar-extensions/move-to-root.png)

インスペクターには読み取り専用の **New Path** フィールドが表示されます。`<avatar root name>/<object name>` を表示し、オブジェクトに **MAEX New Name** コンポーネントがあり **New Name** が空でなければ、代わりにその新しい名前が表示されます。パスはインスペクターが開いている間、定期的に更新されます。

ビルドステップは **Resolving** フェーズの `MoveToRootPass` で、New Name パスの後、NDMF の `AnimatorServicesContext` 内で実行されます。パスは非アクティブなオブジェクト上のコンポーネントも含め、アバター内のすべての **Move To Root** コンポーネントを検索します。それぞれについて:

- オブジェクトの親がすでにアバタールートである場合は何もしません。
- それ以外の場合、パスは `ObjectPathRemapper` でオブジェクトの現在の仮想パスを記録し、オブジェクトをターゲットにしているアニメーションクリップが追従し続けるようにしてから、オブジェクトをアバタールートの下へ再ペアレントします。オブジェクトはワールド位置を保持します。

コンポーネント自体は PlatformFinish で削除されます。対応する **Move To Root Of Reference** コンポーネントも同じパスで処理されます（下記参照）。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
