# 保存前検証を最適化

**保存前検証を最適化** は VRCFury Disabler の **最適化** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

アセットを保存するたびに、VRCFury は保存対象のすべてのパスで壊れた VRCFury コンポーネントを確認し、Packages/com.vrcfury.temp 配下の生成コントローラー・クリップ・その他一時ビルド出力まで LoadAllAssetsAtPath で読み込みます。

## スイッチを有効にしたときの動作

この保存前スキャンで Packages/com.vrcfury.temp/ 配下のパスだけをスキップし、ユーザーのシーン・プレハブ・アセットはこれまでどおり確認します。

`Editor/Patches/OptimizePreSaveVerifierPatch.cs`（`OptimizePreSaveVerifierPatch.OnWillSaveAssets`）が `VF.PreSaveVerifier.OnWillSaveAssets` をパッチします。プレフィックスが入力をフィルタリングしてから元のメソッドを実行させます。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

大きな生成アセットがある場合の保存やビルド時のフラッシュが速くなります。壊れたユーザーコンポーネントの保存ブロックは維持され、一時生成アセットはそもそもユーザー編集の VRCFury コンポーネントではありません。

## 使うべき場面

このカードはパフォーマンス用のスイッチです。ビルド結果は通常の VRCFury と一致するはずで、ビルド時間、エディターの負荷、コンソールのノイズを減らすために有効にできます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `optimize_presave_verifier` / `io.github.ykysnk.vrcfury-disabler.optimize_presave_verifier` |
| UI カード | 最適化 (`optimize`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/OptimizePreSaveVerifierPatch.cs` |
| パッチクラス | `OptimizePreSaveVerifierPatch.OnWillSaveAssets` |
| 対象の VRCFury クラスとメソッド | `VF.PreSaveVerifier.OnWillSaveAssets` |
| パッチの種類 | プレフィックスによる入力フィルタ |

## 関連スイッチ

同じカードの他のスイッチ:

- [コントローラー名の重複排除を最適化](./Optimize-Controller-Name-Dedup.md)
- [アニメーションバインディングレポートを無効にする](./Disable-Animation-Binding-Report.md)
- [進捗更新を最適化](./Optimize-Progress-Updates.md)
- [型指定コンポーネント検索を最適化](./Optimize-Get-Component.md)
- [シェーダープロパティキャッシュを最適化](./Optimize-Shader-Property-Cache.md)
- [メニューパスの分割を最適化](./Optimize-Menu-Path-Split.md)
- [生成アセットのファイル名処理を最適化](./Optimize-Asset-Filename.md)
- [Gizmo 選択更新を最適化](./Optimize-Gizmo-Selection.md)
- [BlendShape 名一覧を最適化](./Optimize-Blendshape-Names.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
