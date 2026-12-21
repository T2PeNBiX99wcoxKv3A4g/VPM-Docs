# SDK 警告の自動抑制を無効にする

**SDK 警告の自動抑制を無効にする** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は VRCFury を使うアバター向けに、パラメーター数超過や Write Defaults 警告など特定の VRChat SDK 検証メッセージを非表示にし、ビルドを止めないようにします。

## スイッチを有効にしたときの動作

それらの SDK 警告／エラーが通常どおり表示され、アップロード検証を止めることがあります。

`Editor/Patches/SuppressSdkWarningsPatch.cs`（`SuppressSdkWarningsPatch.AllowTooManyParameters`）が `VF.Hooks.VrcsdkFixes.AllowTooManyParametersHook.Prefix` をパッチします。プレフィックスが結果を置き換え、元のメソッドをスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

SDK 本来の警告が見えるようになり、アップロード前に修正するか無視設定が必要になることがあります。パラメーターや Write Defaults の問題を調べるのに便利です。

## 使うべき場面

このカードには自動アップグレードのスイッチと VRCFury のエディターフックが入っています。赤いリロード表示のあるスイッチはスクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `suppress_sdk_warnings` / `io.github.ykysnk.vrcfury-disabler.suppress_sdk_warnings` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/SuppressSdkWarningsPatch.cs` |
| パッチクラス | `SuppressSdkWarningsPatch.AllowTooManyParameters` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VrcsdkFixes.AllowTooManyParametersHook.Prefix` |
| パッチの種類 | プレフィックスによる結果上書き |

## 関連スイッチ

同じカードの他のスイッチ:

- [パラメーターコンプレッサーを無効にする](./Parameter-Compressor.md)
- [VRCConstraints への自動変換を無効にする](./Upgrade-To-VRC-Constraints.md)
- [SPS 触覚の自動アップグレードを無効にする](./Auto-Upgrade-SPS.md)
- [バウンディングボックスの自動修正を無効にする](./Bounding-Box-Fix.md)
- [ディスクリプターコライダーの自動修正を無効にする](./Original-Contacts-Fix.md)
- [一時ビルドファイルの自動削除を無効にする](./Avatar-Preprocess-Cleanup.md)
- [Unity 設定の自動変更を無効にする](./Sane-Unity-Settings.md)
- [プレイモード設定の自動変更を無効にする](./Playmode-Settings.md)
- [EditorOnly 削除の遅延を無効にする](./Keep-Editoronly-Longer.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
