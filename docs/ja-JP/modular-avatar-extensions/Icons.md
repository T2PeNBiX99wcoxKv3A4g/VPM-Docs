# アイコンジェネレーター

アイコンジェネレーターコンポーネントは、Modular Avatar メニュー用のプレビューアイコンをレンダリングします。手動でアイコンを描いたりキャプチャしたりする代わりに、メニュー項目が表示する内容を表す Modular Avatar コンポーネントをジェネレーターに指定すると、パッケージがそのオブジェクト（またはオブジェクト群）を透明な PNG にレンダリングし、項目の **アイコン** フィールドに割り当てます。

アイコンは作業中にエディタで生成され、プロジェクトアセットとして保存されるため、エディタ内、プレハブのプレビュー、アバターのビルドで利用できます:

- **MAEX Icon Generator** は同じオブジェクトの Modular Avatar Menu Item、Object Toggle、Shape Changer を読み取ります。
- **MAEX Icon Generator Of Reference** は一覧から参照された任意のオブジェクトを、**MAEX Extra Data - With Shape Key** コンポーネントの任意のシェイプキー値とともにレンダリングします。
- **MAEX Icon Generator Target** は、すでに生成されたアイコンを別の Menu Item にコピーする小さなヘルパーです。

アイコンのレンダリング経路は [One Click Inventory](https://github.com/weasel-club/OneClickInventory)（MIT）に基づいており、そのライセンスは `LICENSE-One-Click-Inventory` としてパッケージに含まれています。

![MAEX Icon Generator インスペクター](/modular-avatar-extensions/icon-generator.png)

## 共通インスペクター

3 つのアイコンジェネレーターのインスペクターは同じ設定カードを共有します。

| フィールド | 説明 |
| --- | --- |
| **アイコン** | 生成された `Texture2D` の読み取り専用プレビュー。 |
| **プリセット** | 生成されたアイコンの `TextureImporter` 用の任意の `Preset`。ターゲットタイプが `TextureImporter` のプリセットのみ受け付けます。選択したプリセットはプロジェクトごとにエディタ環境設定に記憶され、すべてのジェネレーターで使われます。 |
| **幅** | スケーリング後の生成アイコンの幅。既定 `256`。 |
| **高さ** | スケーリング後の生成アイコンの高さ。既定 `256`。 |
| **アイコンを生成** | 現在の設定で即時の再レンダリングを強制します。このコンポーネントが GameObject 上のアクティブなジェネレーターでない場合は無効になります。 |
| **参照追加データを追加...** | この GameObject に `IExtraData` コンポーネントを追加するドロップダウン。このパッケージでは唯一のエントリは **MAEX Extra Data - With Shape Key** です。 |

アイコンが生成されると、PNG の `TextureImporter` は **Alpha Is Transparency** と入力からの **Alpha Source** に設定され、次に選択したプリセット（あれば）が適用されてインポーターが再インポートされます。

生成されたアイコンは `Assets/ModularAvatarExtensionsIconGenerator/` に、40 文字の SHA-1 ハッシュ名を共有する 2 つのファイルとして保存されます:

```
Assets/ModularAvatarExtensionsIconGenerator/
  <hash>.png      Generated icon texture
  <hash>.asset    ModularAvatarExtensionsIcon (stores iconNameWithLastTime)
```

ハッシュは参照されたオブジェクト、そのメッシュ、FBX とマテリアルのアセット GUID、シェイプキーのパス、名前、値から計算されます。ハッシュに名前は含まれないため、同じものをレンダリングする 2 つのジェネレーターは 1 つのアイコンファイルを共有します。`.asset` は同じ入力の 2 番目のハッシュで、アセットファイルの更新時刻を含むもの（`iconNameWithLastTime`）を保存するため、FBX やマテリアルを編集すると新しくレンダリングされ、シーンでコンポーネントを移動してもレンダリングされません。

`ModularAvatarExtensionsIcon` アセットを選択すると、保存された `iconNameWithLastTime` ハッシュと対応する PNG プレビューが表示されます。インスペクターのヘルプには「このファイルはアイコンのハッシュ値を保存するためのものです。」と表示されます。

## アイコン生成のワークフロー

1. メニュー項目（または描画したいオブジェクト）を表す Modular Avatar コンポーネントをアバターに配置します。Modular Avatar Menu Item と同じ GameObject に **MAEX Icon Generator** または **MAEX Icon Generator Of Reference** を追加します。
2. **幅**、**高さ**、必要なら **プリセット** を設定します。
3. パッケージは変更を検出してバックグラウンドでアイコンをレンダリングします: 参照されたオブジェクトを一時的なオブジェクトに複製してアクティブにし、Skinned Mesh Renderer にシェイプキー値を適用し、レイヤー 21 の一時カメラで透明な背景に対してレンダリングし、透明な境界をトリムして結果をターゲットサイズにスケーリングします。
4. 新しい PNG が生成アイコンフォルダーに書き込まれ、Menu Item の **PortableControl.Icon** フィールドに割り当てられ（Undo 可能な "Change Icon" 操作として記録されます）、ジェネレーターの **アイコン** フィールドが更新されます。
5. アバターのビルド時、NDMF パス `io.github.ykysnk.ModularAvatarExtensions.IconGenerator`（Generating フェーズ、表示名 "Modular Avatar Extensions Icon Generator"）が、各ジェネレーターの生成済みテクスチャをその GameObject 上の `ModularAvatarMenuItem` のアイコンに書き込みます。

自動生成は、シーン内のジェネレーターに対してエディタの編集モードでのみ実行され、コンパイル中、アセットのインポート中、再生モードへの移行中はスキップされます。解決されたオブジェクトがないジェネレーター、またはオブジェクトにメッシュがない場合はファイルを生成しません。**幅** や **高さ** だけを変更してもハッシュは変わらないため、**アイコンを生成** を押して新しいサイズで再レンダリングします。

## MAEX Icon Generator

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator**

このコンポーネントは、同じ GameObject 上の Modular Avatar コンポーネントからオブジェクトとシェイプキーを取得します:

| ソース | 描画される内容 |
| --- | --- |
| **MA Menu Item** | 同じ GameObject に必要。その `PortableControl.Icon` が生成アイコンを受け取ります。 |
| **MA Object Toggle** | Menu Item のコントロール種別が **SubMenu** でない限り必要。通常のメニュー項目では、トグルの **Objects** 一覧が描画されます。**SubMenu** の場合は、子オブジェクト（非アクティブも含む）上のすべての `ModularAvatarObjectToggle` が代わりにそのオブジェクトを提供します。 |
| **MA Shape Changer** | 任意。オブジェクトが解決されるすべてのシェイプが適用されます: シェイプキー名と値、または **Set** 以外の変更タイプでは `100`。 |

`ModularAvatarMenuItem` がオブジェクトにない場合、エラーボックスに **「MA Menu Item」コンポーネントが見つかりません。** が表示されます。Menu Item が **SubMenu** でなく `ModularAvatarObjectToggle` もない場合、2 つ目のエラーボックスに **「MA Object Toggle」コンポーネントが見つかりません。** が表示されます。これらはインスペクターの通知のみで、必要なコンポーネントが欠けている間は何も生成されません。

## MAEX Icon Generator Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Of Reference**

![MAEX Icon Generator Of Reference インスペクター](/modular-avatar-extensions/icon-generator-of-reference.png)

このバリアントは Object Toggle や Shape Changer を読み取りません。代わりに、明示的な参照オブジェクトの一覧と、追加データからの任意のシェイプキー値をレンダリングします。

- **Object References** は `AvatarObjectReference` エントリの並べ替え可能な一覧です。各エントリはコンポーネントのオブジェクトからの相対で解決され、アバター上の任意のオブジェクトを指せます。解決されたすべてのオブジェクトがまとめてレンダリングされます。
- このコンポーネントには同じ GameObject 上の **Modular Avatar Menu Item** が引き続き必要です。ない場合、インスペクターに **「MA Menu Item」コンポーネントが見つかりません。** が表示され、生成されたアイコンはメニュー項目に割り当てられません。
- **参照追加データを追加...** は同じ GameObject に追加データコンポーネントを追加します。**MAEX Extra Data - With Shape Key** はこのジェネレーターが読み取り、その `ShapeKeyValueReference` エントリがレンダリングされた複製に適用されます。

**Reference** が **Object References** 一覧内の GameObject に解決され、そのオブジェクトが `SkinnedMeshRenderer` を持ち、**Shape Key Name** がそのレンダラーの共有メッシュに存在するシェイプキーエントリのみが使われます。`0` 以下の値は無視されます。

## MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

これは、別のジェネレーターが生成したアイコンを、自身の GameObject 上の Menu Item に割り当てるエディタ専用のヘルパーです。何もレンダリングせず、独自の設定カードも持ちません。

| フィールド | 説明 |
| --- | --- |
| **アイコンジェネレーター** | ソースジェネレーター。`MAEX Icon Generator` または `MAEX Icon Generator Of Reference` を受け付けます。 |

このコンポーネントは同じ GameObject 上の **Modular Avatar Menu Item** を必要とし、ない場合はインスペクターに **「MA Menu Item」コンポーネントが見つかりません。** が表示されます。オブジェクトがシーン内でアクティブな間、エディタはソースジェネレーターの現在の **アイコン** テクスチャとこのオブジェクトの Menu Item の **PortableControl.Icon** が異なるたびにコピーします。これにより、ジェネレーターを複製せずに 1 つの生成アイコンを複数のメニューエントリで共有できます。コピーされた割り当ては Menu Item に保存されます。

![MAEX Icon Generator Target インスペクター](/modular-avatar-extensions/icon-generator-target.png)

## 1 つのオブジェクトに複数のジェネレーター

`MAEX Icon Generator` と `MAEX Icon Generator Of Reference` は両方とも同じ GameObject に配置できます（各タイプはオブジェクトごとに 1 つに制限されます）。オブジェクト上の最初のジェネレーターコンポーネントのみが生成を行い、それ以外は情報ボックス **「このコンポーネントは最初のコンポーネントではありません。アイコン生成は無効化されています。」** を表示し、**アイコンを生成** ボタンが無効になります。アクティブなジェネレーターは GameObject 上のすべてのジェネレーターコンポーネントからオブジェクトとシェイプキー値を合わせ、結果のアイコンテクスチャとハッシュをそれらと共有します。

## MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key インスペクター](/modular-avatar-extensions/extra-data-with-shape-key.png)

このコンポーネントは **MAEX Icon Generator Of Reference** 用のシェイプキー値を保存します。並べ替え可能な一覧 **Shape Key Values** が 1 つあり、各エントリは `ShapeKeyValueReference` です:

- **Reference** — ブレンドシェイプを設定するオブジェクトへの `AvatarObjectReference`。
- **Shape Key Name** — 参照されたオブジェクトの `SkinnedMeshRenderer` から読み取ったブレンドシェイプ名のドロップダウン。参照がブレンドシェイプを持つレンダラーに解決されない場合は無効になり、シェイプがない場合は赤い **Empty** を表示し、メッシュにそのシェイプがもう含まれていない場合は保存された名前を赤で表示します。
- **Value** — レンダリング前にレンダラーの複製に適用するブレンドシェイプの重み。正の値のみが適用されます。

エントリは、参照されたオブジェクトが所有するジェネレーターの **Object References** 一覧にも記載されている場合にのみ使われます。

## ツールメニュー

パッケージは **Tools &gt; Modular Avatar EX** の下にアイコンのメンテナンスコマンドを追加します:

| コマンド | 説明 |
| --- | --- |
| **Apply Preset To All Icons** | 現在選択されている TextureImporter プリセットを、`Assets/ModularAvatarExtensionsIconGenerator` 内のすべての `*.png` に適用します。プリセットが選択されていない場合は何もしません。 |
| **Force Generate All Icons In Scene** | 開いているシーンのすべてのジェネレーターを、キャンセル可能な進行状況バー付きで再生成します。 |
| **Clean Unused Icons** | メモリ内のどのジェネレーターからも参照されていない、または `Assets` と `Packages` のどのシーンやプレハブの `iconName` フィールドからも参照されていない生成アイコンを削除します。**Project Settings &gt; Editor &gt; Asset Serialization** を **Force Text** に設定しておく必要があります。 |
| **Clean Empty Icons** | 使用できない生成ファイルを削除します: 40 文字の小文字 16 進ハッシュではない名前、完全に透明な PNG、PNG の片方が欠けているもの、または `.png` のない孤立した `.asset`。 |

どちらのクリーンアップコマンドも確認を求め、一致する `.png` と `.asset` のペアを削除します。

## レンダリングの詳細

コンポーネントのエディタ側の部分はすべてのジェネレーターで共有されています。アイコンをレンダリングするとき、次のことを行います:

- 参照された各 GameObject を一時的な非表示のルートの下に複製してアクティブにするので、非アクティブな切り替えオブジェクトもアイコンに表示されます。
- 複製された Skinned Mesh Renderer にシェイプキーの重みを適用します。重みが `0` より大きい有効なシェイプインデックスのみが設定されます。
- 複製をレイヤー `21` に移動します。これは一時カメラのカリングマスクに含まれる唯一のレイヤーです。
- 一時カメラをオブジェクトに向けて透明な背景で、結合されたレンダラーのバウンズを収めます。
- `2048 x 2048` の RGBA レンダーテクスチャにレンダリングし、ピクセルを読み取り、完全に透明な境界をトリムしてから、結果を **幅** × **高さ** にスケーリングして PNG としてエンコードします。
- `<hash>.png` と `<hash>.asset` を書き込み、アセットの `iconNameWithLastTime` を更新し、アルファ透過設定で PNG を再インポートし、選択したプリセットのターゲットが `TextureImporter` であれば適用し、テクスチャを Menu Item に割り当てます。

GameObject 上の最初のジェネレーターのみがこの処理を行います。同じオブジェクト上の他のジェネレーターコンポーネントは、独自にレンダリングせずに最初のジェネレーターのテクスチャとアイコン名をコピーします。

## インスペクターの警告

| メッセージ | コンポーネント | 表示される条件 |
| --- | --- | --- |
| 「MA Menu Item」コンポーネントが見つかりません。 | アイコンジェネレーター、Icon Generator Of Reference、Icon Generator Target | GameObject に `ModularAvatarMenuItem` がない。 |
| 「MA Object Toggle」コンポーネントが見つかりません。 | アイコンジェネレーター | Menu Item が **SubMenu** でなく、GameObject に `ModularAvatarObjectToggle` がない。 |
| このコンポーネントは最初のコンポーネントではありません。アイコン生成は無効化されています。 | アイコンジェネレーター、Icon Generator Of Reference | GameObject 上で別のジェネレーターコンポーネントが先にある。**アイコンを生成** ボタンは無効。 |

Menu Item と Object Toggle の警告はエラーボックスで、最初のコンポーネントでない通知は情報ボックスです。警告は表示のみで、コンポーネントは引き続きエディタのチェッカーに登録されますが、必要なコンポーネントが追加されるまで有効なオブジェクトは解決されません。

## アイコンアセットとハッシュ

`ModularAvatarExtensionsIcon` は、生成されたすべての PNG の隣にある小さな `ScriptableObject` です。2 つの状態を保存します:

- ジェネレーターの `iconName`。PNG とアセットの名前になる 40 文字の SHA-1 ハッシュ。
- `iconNameWithLastTime`。各マテリアルアセットと FBX ファイルの最終更新時刻も含む 2 番目の SHA-1 ハッシュ。

オブジェクトやシェイプキーが変更されると、ジェネレーターは新しいハッシュを計算して新しいファイルをレンダリングします。古いファイルは自動的には削除されないため、**Clean Unused Icons** が必要になります。FBX やマテリアルファイルだけがディスク上で変更された場合、通常のハッシュは同じですがタイムスタンプハッシュが変わるため、アイコンは同じパスに再レンダリングされます。タイムスタンプハッシュは、Unity の外で行われた編集をジェネレーターが検出できるようにもします。

ビルド時、NDMF パスは何もレンダリングせず、これらのハッシュも読み取りません。各ジェネレーターのすでにシリアライズされた `IconTexture` を、同じ GameObject 上の `ModularAvatarMenuItem` の `PortableControl.Icon` にコピーするだけです。Icon Generator Target のエントリは、オブジェクトがシーン内でアクティブな間、エディタのティッカーによって同期されます。

## トラブルシューティング

- **コンポーネントを追加してもアイコンが表示されない。** エラーボックスを確認してください: ジェネレーターには同じ GameObject 上の `ModularAvatarMenuItem` が必要で、`MAEX Icon Generator` は Menu Item が **SubMenu** でない限り `ModularAvatarObjectToggle` も必要です。参照がメッシュ付きのレンダラーを持つオブジェクトに解決されることを確認してください。
- **幅や高さを変更してもアイコンが変わらない。** サイズはハッシュに含まれません。**アイコンを生成** を押して、既存のアイコン名を新しいサイズで再レンダリングします。
- **モデルやマテリアルを編集してもアイコンが変わらない。** タイムスタンプハッシュは次の自動チェック（エディタがアイドル状態の間 2 から 10 秒ごと）で検出するはずです。**アイコンを生成** を押して強制するか、**Tools &gt; Modular Avatar EX &gt; Force Generate All Icons In Scene** を使ってください。
- **シェイプキーの値が反映されない。** **MAEX Extra Data - With Shape Key** の参照オブジェクトは、同じ GameObject 上の `MAEX Icon Generator Of Reference` の **Object References** にも記載され、そのブレンドシェイプを含む `SkinnedMeshRenderer` を使い、正の値を持っている必要があります。
- **生成されたアイコンが間違ったエントリに割り当てられる。** `MAEX Icon Generator` と `MAEX Icon Generator Of Reference` は自身の GameObject 上の `ModularAvatarMenuItem` に書き込みます。**MAEX Icon Generator Target** の **アイコンジェネレーター** フィールドを使って、同じアイコンを別の Menu Item にコピーしてください。
- **Clean Unused Icons が実行を拒否する。** **Project Settings &gt; Editor &gt; Asset Serialization** を **Force Text** に設定してください。コマンドはシリアライズされたシーンとプレハブのファイルをスキャンして `iconName` 参照を探します。

## 要件と制限

- Modular Avatar（`nadena.dev.modular-avatar`）が Menu Item、Object Toggle、Shape Changer コンポーネントと、アイコンパスが実行される NDMF ビルドパイプラインを提供します。
- 生成はエディタ専用です。PNG はビルド前にすでに生成されて割り当てられています。ビルド時、パスはジェネレーターのシリアライズされたテクスチャ参照をメニュー項目に書き込むだけです。
- 生成と自動チェックはシーンオブジェクトにのみ適用され、シーンの外にあるプレハブアセットには適用されません。シーンに配置されたプレハブインスタンスは通常どおり動作します。
- アイコンは生成に成功した後にのみ存在します。オブジェクトを解決しないジェネレーター、またはメッシュのないオブジェクトのみを解決するジェネレーターは何も書き込まず、Menu Item のアイコンを変更しません。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [アバターとレンダリング](./Avatar-and-Rendering.md)
