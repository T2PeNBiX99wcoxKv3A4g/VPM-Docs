# Expression parameter inspector fix を無効化

**Expression parameter inspector fix を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

Unity 6 でインスペクター表示時に Expression Parameter の幅と符号がリセットされないようにします。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.VrcsdkFixes.FixExpressionParameterInspectorHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

SDK パネルで余計なプロンプトや警告が出る、編集が失われる、再生モードで不具合が出る場合があります。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_fix_expression_parameter_inspector` / `io.github.ykysnk.vrcfury-disabler.hook_fix_expression_parameter_inspector` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixExpressionParameterInspectorHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [SDK control panel in Play Mode を無効化](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [SDK builder tab default を無効化](./Hook-Default-To-Builder-Tab.md)
- [Hide Unity 2022 recommendation を無効化](./Hook-Hide-Unity-2022-Recommendation.md)
- [Hide generated XR settings を無効化](./Hook-Hide-XR-Settings.md)
- [SDK inspector saving fix を無効化](./Hook-Fix-Inspector-Saving.md)
- [Layer mask undo fix を無効化](./Hook-Fix-Layer-Mask-Undo.md)
- [Destroyed avatar selector fix を無効化](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [Test upload thumbnail error fix を無効化](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [Contact receiver inspector refresh を無効化](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [Remove dead SDK editors を無効化](./Hook-Remove-Dead-Editors.md)
- [Skip TMP Essentials prompt を無効化](./Hook-Skip-TMP-Essentials-Prompt.md)
- [Suppress blueprint warning を無効化](./Hook-Suppress-Blueprint-Warning.md)
- [SDK validator platform fix を無効化](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [Unowned avatar clear crash fix を無効化](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [Allow missing Animator error fix を無効化](./Hook-Allow-Missing-Animator.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
