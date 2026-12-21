# パラメーターコンプレッサーを無効にする

**パラメーターコンプレッサーを無効にする** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は表現パラメーターを生成レイヤーへ圧縮し、デスクトップ用の同期データを保存してモバイル向けパラメーターを揃え、トグルの多いアバターが VRChat の 256 ビット同期上限に収まるようにします。

## スイッチを有効にしたときの動作

圧縮とデスクトップ／モバイル調整をスキップしますが、デバッグコピーとビルドレポートは引き続き実行されます。

`Editor/Patches/ParameterCompressorPatch.cs`（`ParameterCompressorPatch.SkipParameterCompressor`）が `VF.Service.Compressor.ParameterCompressorService.Apply` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

同期パラメーターが多いアバターは上限を超えてアップロードに失敗したり、デスクトップとモバイルで動作が一致しなかったりすることがあります。表現パラメーターを自分で管理する場合だけ使ってください。

## 使うべき場面

このカードには自動アップグレードのスイッチと VRCFury のエディターフックが入っています。赤いリロード表示のあるスイッチはスクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `parameter_compressor` / `io.github.ykysnk.vrcfury-disabler.parameter_compressor` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/ParameterCompressorPatch.cs` |
| パッチクラス | `ParameterCompressorPatch.SkipParameterCompressor` |
| 対象の VRCFury クラスとメソッド | `VF.Service.Compressor.ParameterCompressorService.Apply` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [VRCConstraints への自動変換を無効にする](./Upgrade-To-VRC-Constraints.md)
- [SPS 触覚の自動アップグレードを無効にする](./Auto-Upgrade-SPS.md)
- [バウンディングボックスの自動修正を無効にする](./Bounding-Box-Fix.md)
- [ディスクリプターコライダーの自動修正を無効にする](./Original-Contacts-Fix.md)
- [一時ビルドファイルの自動削除を無効にする](./Avatar-Preprocess-Cleanup.md)
- [SDK 警告の自動抑制を無効にする](./Suppress-SDK-Warnings.md)
- [Unity 設定の自動変更を無効にする](./Sane-Unity-Settings.md)
- [プレイモード設定の自動変更を無効にする](./Playmode-Settings.md)
- [EditorOnly 削除の遅延を無効にする](./Keep-Editoronly-Longer.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
