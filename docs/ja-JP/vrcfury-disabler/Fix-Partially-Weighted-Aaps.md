# 部分ウェイト AAP の保護を無効にする

**部分ウェイト AAP の保護を無効にする** は VRCFury Disabler の **コントローラーとアニメーション** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

部分的に Animator パラメーター（AAP）を駆動するブレンドツリーにウエイト 0 の保護クリップを追加し、中途半端な重みでパラメーター既定値が上書きされないようにします。

## スイッチを有効にしたときの動作

その保護クリップを追加しません。

`Editor/Patches/FixPartiallyWeightedAapsPatch.cs`（`FixPartiallyWeightedAapsPatch.SkipFixPartiallyWeightedAaps`）が `VF.Service.FixPartiallyWeightedAapsService.Apply` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

AAP 値をアニメーションするブレンドツリーのウエイトが 100% 未満のとき、意図しないポーズ・マテリアル・トグルの変化が起きることがあります。そのような AAP アニメーションを使わない場合だけ無効にしてください。

## 使うべき場面

このカードは VRCFury によるコントローラー、パラメーター、ブレンドツリー、メニューの書き換えを扱います。ビルドされるコントローラーや同期コストが通常と異なる場合があります。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_partially_weighted_aaps` / `io.github.ykysnk.vrcfury-disabler.fix_partially_weighted_aaps` |
| UI カード | コントローラーとアニメーション (`controllers`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixPartiallyWeightedAapsPatch.cs` |
| パッチクラス | `FixPartiallyWeightedAapsPatch.SkipFixPartiallyWeightedAaps` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FixPartiallyWeightedAapsService.Apply` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [AAP パラメーターの非同期化を無効にする](./Unsync-AAP-Parameters.md)
- [VRChat グローバルパラメーターの非同期化を無効にする](./Unsync-VRC-Globals.md)
- [同期パラメータードライバーのローカル化分割を無効にする](./Local-Synced-Drivers.md)
- [アニメーションツリーのフラット化を無効にする](./Flatten-Trees.md)
- [Layer to Tree 最適化を無効にする](./Layer-To-Tree.md)
- [ブレンドツリー長さの自動修正を無効にする](./Fix-Tree-Length.md)
- [空のモーションの自動補完を無効にする](./Fix-Empty-Motion.md)
- [ディスクリプター BlendShape の分離を無効にする](./Separate-Descriptor-Blendshapes.md)
- [Action 競合リゾルバーを無効にする](./Action-Conflict-Resolver.md)
- [トラッキング競合リゾルバーを無効にする](./Tracking-Conflict-Resolver.md)
- [メニューの自動並べ替えと整理を無効にする](./Finalize-Menu.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
