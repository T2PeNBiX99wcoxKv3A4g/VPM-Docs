# Gesture/FX レイヤー移動を無効にする

**Gesture/FX レイヤー移動を無効にする** は VRCFury Disabler の **アバター構造** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は Gesture と FX コントローラー間の競合を直すため、レイヤーを自動で移動またはコピーし、手のジェスチャーと FX レイヤーを揃えます。

## スイッチを有効にしたときの動作

その自動移動を完全にスキップし、両方のコントローラーを自分で配置した状態のままにします。

`Editor/Patches/FixMasksServicePatch.cs`（`FixMasksServicePatch.SkipGestureFxLayerMove`）が `VF.Service.FixMasksService.FixGestureFxConflict` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

フルコントローラー統合やトグルレイヤーなど、VRCFury の自動移動・複製に依存している場合、一部のジェスチャーやメニュートグルが動かなくなることがあります。レイヤーを手動で整理してください。

## 使うべき場面

このカードはビルド時に VRCFury がアバターへ適用する構造修正を扱います。無効にすると作成したデータがそのまま残るため、ビルド結果が通常の VRCFury と異なる場合があります。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `gesture_fx_layer_move` / `io.github.ykysnk.vrcfury-disabler.gesture_fx_layer_move` |
| UI カード | アバター構造 (`avatar`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixMasksServicePatch.cs` |
| パッチクラス | `FixMasksServicePatch.SkipGestureFxLayerMove` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FixMasksService.FixGestureFxConflict` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [マスクとベースレイヤーの自動修正を無効にする](./Mask-Base-Fix.md)
- [オブジェクト名の自動変更を無効にする](./Animation-Safe-Rename.md)
- [Prefab オーバーライドの自動復元を無効にする](./Prefab-Override-Revert.md)
- [追加 Avatar ディスクリプタの削除を無効にする](./Remove-Extra-Descriptors.md)
- [Animator の自動追加・修正を無効にする](./Fix-Invalid-Animator.md)
- [デフォルト Additive の削除を無効にする](./Remove-Default-Controllers.md)
- [Humanoid Hips の自動修正を無効にする](./Fix-Humanoid-Hips.md)
- [無効なレイヤー配列の修正を無効にする](./Fix-Invalid-Layers.md)
- [未設定の Playable Layer の自動補完を無効にする](./Fill-Unset-Playable-Layers.md)
- [空のアニメーションの自動整理を無効にする](./Cleanup-Empty-Layers.md)
- [Write Defaults の自動修正を無効にする](./Fix-Write-Defaults.md)
- [コントローラーパラメーターの修正を無効にする](./Fix-Bad-Controller-Params.md)
- [重複したコントローラー名の自動リネームを無効にする](./Unique-Controller-Names.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
