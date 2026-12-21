# Action 競合リゾルバーを無効にする

**Action 競合リゾルバーを無効にする** は VRCFury Disabler の **コントローラーとアニメーション** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

複数のアクションが同じ Playable Layer のウエイトを奪い合わないよう、VRCFury は Action PlayableLayerControl ビヘイビアをレイヤーごとのコントロールに書き換えます。

## スイッチを有効にしたときの動作

それらのビヘイビアを作成時のまま残します。

`Editor/Patches/ActionConflictResolverPatch.cs`（`ActionConflictResolverPatch.SkipActionConflictResolver`）が `VF.Service.ActionConflictResolverService.Apply` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

複数の VRCFury アクションが同じ Playable Layer を制御している場合、意図しないレイヤーが有効になったり、ウエイトが期待どおりに合成されなかったりすることがあります。アクションが 1 つだけの単純な構成では通常影響ありません。

## 使うべき場面

このカードは VRCFury によるコントローラー、パラメーター、ブレンドツリー、メニューの書き換えを扱います。ビルドされるコントローラーや同期コストが通常と異なる場合があります。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `action_conflict_resolver` / `io.github.ykysnk.vrcfury-disabler.action_conflict_resolver` |
| UI カード | コントローラーとアニメーション (`controllers`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/ActionConflictResolverPatch.cs` |
| パッチクラス | `ActionConflictResolverPatch.SkipActionConflictResolver` |
| 対象の VRCFury クラスとメソッド | `VF.Service.ActionConflictResolverService.Apply` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [AAP パラメーターの非同期化を無効にする](./Unsync-AAP-Parameters.md)
- [VRChat グローバルパラメーターの非同期化を無効にする](./Unsync-VRC-Globals.md)
- [同期パラメータードライバーのローカル化分割を無効にする](./Local-Synced-Drivers.md)
- [アニメーションツリーのフラット化を無効にする](./Flatten-Trees.md)
- [Layer to Tree 最適化を無効にする](./Layer-To-Tree.md)
- [部分ウェイト AAP の保護を無効にする](./Fix-Partially-Weighted-Aaps.md)
- [ブレンドツリー長さの自動修正を無効にする](./Fix-Tree-Length.md)
- [空のモーションの自動補完を無効にする](./Fix-Empty-Motion.md)
- [ディスクリプター BlendShape の分離を無効にする](./Separate-Descriptor-Blendshapes.md)
- [トラッキング競合リゾルバーを無効にする](./Tracking-Conflict-Resolver.md)
- [メニューの自動並べ替えと整理を無効にする](./Finalize-Menu.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
