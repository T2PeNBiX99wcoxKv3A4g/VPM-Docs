# Disable UdonBehaviour OnDisable in teardown を無効化

**Disable UdonBehaviour OnDisable in teardown を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

再生モード終了時の UdonBehaviour.OnDisable を回避します。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.VrcsdkFixes.DisableUdonBehaviourOnDisableOutsidePlaymodeHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

ワールドプロジェクトで、このパッチが直していた SDK／ClientSim／UdonSharp の不具合が再発する可能性があります。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_disable_udon_behaviour_on_disable_outside_playmode` / `io.github.ykysnk.vrcfury-disabler.hook_disable_udon_behaviour_on_disable_outside_playmode` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.DisableUdonBehaviourOnDisableOutsidePlaymodeHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [Restore Udon materials for Play Mode を無効化](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [ClientSim EditorOnly cleanup timing fix を無効化](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [ClientSim networking reset fix を無効化](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [ClientSim player storage save gate を無効化](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [World build flag on Build and Reload を無効化](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [Speed up UdonSharp upgrades を無効化](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [Suppress Udon console spam を無効化](./Hook-Suppress-Udon-Console-Spam.md)
- [UdonSharp script creation path fix を無効化](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [UdonSharp inspector first-draw fix を無効化](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [Udon serialization null crash fix を無効化](./Hook-Value-Cannot-Be-Null-Fix.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
