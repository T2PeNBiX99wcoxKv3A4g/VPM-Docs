# MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** は、アバターのビルド中にオブジェクトの名前を変更しつつ、アニメーションクリップが名前変更後のオブジェクトを指し続けるようにします。

![MAEX New Name インスペクター](/modular-avatar-extensions/new-name.png)

インスペクターには **Settings** セクションがあり、以下を含みます:

- **New Name**: オブジェクトに付ける名前（`newName`）。ツールチップは *「このオブジェクトの新しい名前」* です。フィールドが空のままの場合、エディターで検証されるときにオブジェクトの現在の名前で埋められます。
- **Change in Inspector**: トグル（`changeOnInspector`）で、ラベルは **Change in Inspector**、ツールチップは *「インスペクターで名前を変更」*。オンのとき、エディターで **New Name** を変更するとシーンオブジェクトも即座に名前変更され、Undo（"Change Object Name"）として記録され、オブジェクトとコンポーネントの両方がダーティになります。オフのときは、名前はビルド中にのみ変更されます。

フィールドの下には 2 つの無効なオブジェクトフィールドのプレビュー行があり、現在のオブジェクト、矢印、およびラベルが **New Name** の値である 2 番目のフィールドを表示します。

ビルドステップは **Resolving** フェーズの `NewNamePass` で、`MoveToRootPass` の前、`AnimatorServicesContext` 内で実行されます。アバター内の非アクティブなオブジェクトも含め、すべての New Name コンポーネントを検索します。**New Name** が空のコンポーネントは *「新しい名前が設定されていません。」* を報告してスキップされます。その他のコンポーネントについては、パスはまず `ObjectPathRemapper` でオブジェクトの現在の仮想パスを記録し、その後で新しい名前を割り当てます。パスを先に記録することが、名前変更後もアニメーションクリップが古いパスを指し続けるのではなくオブジェクトに追従できる理由です。コンポーネントは PlatformFinish で削除されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
