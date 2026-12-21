# BlendShape 名一覧を最適化

**BlendShape 名一覧を最適化** は VRCFury Disabler の **最適化** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

RendererExtensions.GetBlendshapeNames はレンダラーの BlendShape を参照するたびに Enumerable.Range、Select、ToImmutableHashSet で ImmutableHashSet を構築し、LINQ イテレータと不変セットを割り当てます。

## スイッチを有効にしたときの動作

メッシュの BlendShape インデックスから事前サイズ指定の HashSet に直接追加し、メッシュが未設定なら空のセットを返します。

`Editor/Patches/RendererExtensionsPatch.cs`（`RendererExtensionsPatch.OptimizeGetBlendshapeNames`）が `VF.Utils.RendererExtensions.GetBlendshapeNames` をパッチします。プレフィックスが元の実装を最適化された同等の実装に置き換えます。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

BlendShape が多いメッシュのリンク、ディスクリプタ分離、フェイストラッキング走査が速くなります。返される名前と検索結果は同一です。

## 使うべき場面

このカードはパフォーマンス用のスイッチです。ビルド結果は通常の VRCFury と一致するはずで、ビルド時間、エディターの負荷、コンソールのノイズを減らすために有効にできます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `optimize_blendshape_names` / `io.github.ykysnk.vrcfury-disabler.optimize_blendshape_names` |
| UI カード | 最適化 (`optimize`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/RendererExtensionsPatch.cs` |
| パッチクラス | `RendererExtensionsPatch.OptimizeGetBlendshapeNames` |
| 対象の VRCFury クラスとメソッド | `VF.Utils.RendererExtensions.GetBlendshapeNames` |
| パッチの種類 | プレフィックスによる高速置換 |

## 関連スイッチ

同じカードの他のスイッチ:

- [コントローラー名の重複排除を最適化](./Optimize-Controller-Name-Dedup.md)
- [アニメーションバインディングレポートを無効にする](./Disable-Animation-Binding-Report.md)
- [進捗更新を最適化](./Optimize-Progress-Updates.md)
- [型指定コンポーネント検索を最適化](./Optimize-Get-Component.md)
- [シェーダープロパティキャッシュを最適化](./Optimize-Shader-Property-Cache.md)
- [保存前検証を最適化](./Optimize-PreSave-Verifier.md)
- [メニューパスの分割を最適化](./Optimize-Menu-Path-Split.md)
- [生成アセットのファイル名処理を最適化](./Optimize-Asset-Filename.md)
- [Gizmo 選択更新を最適化](./Optimize-Gizmo-Selection.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
