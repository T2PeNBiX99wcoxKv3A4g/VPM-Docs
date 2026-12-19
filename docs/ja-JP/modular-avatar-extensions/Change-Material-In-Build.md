# MAEX Change Material In Build（非推奨）

![MAEX Change Material In Build インスペクター](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** は非推奨で、Add Component メニューからは非表示です。代わりに Modular Avatar の **MA Material Swap**（`ModularAvatarMaterialSwap`）を使用してください。これはリアクティブコンポーネントなので、Modular Avatar のリアクティブオブジェクトシステムで動作し、Modular Avatar のトグルで制御できます。

インスペクターの上部に **非推奨のコンポーネント** の通知と **MA Material Swap に置き換える** ボタンが表示されます。通知とボタンはパッケージの再利用可能な `MaexDeprecationNotice` UI 要素で作られています。ボタンをクリックすると、選択した各コンポーネントが同じ GameObject 上の `ModularAvatarMaterialSwap` に置き換えられ、非推奨のコンポーネントが 1 つの Undo グループで削除されます:

- **Root** は同じ GameObject を指す `AvatarObjectReference` に設定されるため、置き換えはそのオブジェクトとその子だけに適用されます。
- **Swaps** には置き換えたスロットごとに 1 つのエントリが入り、そのスロットに現在割り当てられているマテリアル（`From`）を置き換え用マテリアル（`To`）にマッピングします。
- **Quick Swap Mode** は **None** に設定されます。

コンポーネントの GameObject に `Renderer` がない場合、`From` に使うスロットのマテリアルがないため、ボタンは無効になります。

`ModularAvatarMaterialSwap` はスロットインデックスではなくマテリアルのアセット参照で照合します。そのため、同じ `From` マテリアルを使う **Root** 以下のすべてのスロット（および子レンダラー）が同じ `To` マテリアルに置き換わります。同じマテリアルが複数のスロットに現れ、それぞれ異なる置き換えが必要な場合や、1 つのスロットまたはオブジェクトだけを変更したい場合は、置き換え後に生成されたスワップを調整してください。Modular Avatar の **MA Material Setter** は `MaterialIndex` で特定のレンダラースロットを対象にできます。

既存のコンポーネントは後方互換性のために引き続き動作します。

インスペクターは、マテリアル変更（`MaterialChangeData` エントリ）の並べ替え可能な一覧を、下部の追加と削除ボタンとともに表示します。各エントリには 2 つの行があります:

- **スロットピッカー**: 対象 `Renderer` のマテリアルスロットを一覧表示するドロップダウンで、`Element 0: <material name>`（マテリアルのないスロットでは `Element 0: Empty`）として整形されます。閉じたフィールドは選択したスロットを `Element 0` と表示します。スロットを選ぶと、隣のプレビューフィールドにそのスロットに現在入っているマテリアルも入ります。内部データはスロットのインデックス（`MaterialIndex`）を保存します。
- **変更先のマテリアル**: 置き換え用の `Material` アセット用の Object フィールド（シーンオブジェクトは不可）。エントリの `Material` として保存されます。
- それらの間にある読み取り専用の Object フィールドは、選択したスロットに現在割り当てられているマテリアルをプレビューとして表示します。

同じオブジェクトに `Renderer` が見つからない場合、各エントリに警告 **Renderer is not assigned or found in the target component.** が表示されます。コンポーネントはキャッシュされた `Renderer` 参照を保持し、コンポーネントが検証されるときに更新されます。カスタム UI が利用できないプレハブオーバーライドの比較では、各エントリは保存されたスロットインデックスとマテリアルフィールドの単純な表示にフォールバックします。

## 従来のビルドパス

`ChangeMaterialInBuildPass` は MAEX プラグインの **Generating** フェーズ（プラグインはすべてのプラットフォームで実行され、このフェーズは Modular Avatar の **Transforming** フェーズより前です）に変更を適用します:

- アバター階層内のすべての `ModularAvatarExtensionsChangeMaterialInBuild` を、非アクティブなオブジェクトも含めて見つけ、見つけた数をログ出力します。
- 各コンポーネントについて、`GetComponent<Renderer>()` で同じ GameObject 上の `Renderer` を取得します。ない場合は致命的ではないエラーを報告してそのコンポーネントをスキップします:
  - **レンダラーが見つかりません**: 「Change Material In Build コンポーネントのオブジェクトにレンダラーがありません。」ヒントは「レンダラーがあるオブジェクトにコンポーネントを置いてください。」
- レンダラーの `sharedMaterials` を 1 回読み取り、`MaterialChangeData` を `MaterialIndex` のみで比較してエントリをスロットインデックスで重複排除します。一覧に同じスロットのエントリが複数ある場合、そのスロットでは最初のエントリのみが使われます。
- インデックスが `0` 未満、またはマテリアルスロットの数以上のエントリは致命的ではないエラーとして報告されます。最初の無効なエントリのみが報告され、有効なエントリは引き続き適用されます:
  - **マテリアルのインデックスが範囲外です**: 「マテリアルのインデックス {0} は範囲外です（レンダラーのマテリアルは {1} 個）。」`{0}` にはインデックス、`{1}` にはスロット数が入ります。ヒントは「レンダラーにあるスロットを選ぶか、先にマテリアルを追加してください。」
- 有効な各エントリは、そのエントリのインデックスにある共有マテリアル配列に置き換え用マテリアルを書き込みます。置き換え用マテリアルが残っていないエントリは、そのスロットをマテリアルなしにクリアします。更新された配列は `renderer.sharedMaterials` で書き戻されるので、ビルドされたアバターのレンダラーは置き換えを使います。プロジェクトのソースアセットとビルド外のシーンレンダラーは変更されません。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
