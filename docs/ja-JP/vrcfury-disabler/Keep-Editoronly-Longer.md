# EditorOnly 削除の遅延を無効にする

**EditorOnly 削除の遅延を無効にする** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は VRCSDK の EditorOnly オブジェクト削除コールバックを独自の遅延処理に置き換え、アバターの前処理中に EditorOnly オブジェクトを長く残します。

## スイッチを有効にしたときの動作

SDK 本来の削除コールバックをそのまま使います。

`Editor/Patches/KeepEditorOnlyLongerPatch.cs`（`KeepEditorOnlyLongerPatch.SkipKeepEditorOnlyLonger`）が `VF.Hooks.VrcsdkFixes.KeepEditorOnlyComponentsLongerHook.Init` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

EditorOnly オブジェクトが VRCFury の想定より早く削除され、前処理中にそれらを参照する VRCFury 機能が失敗することがあります。そのような参照がない通常のアバターは大抵動きます。

## 使うべき場面

このカードには自動アップグレードのスイッチと VRCFury のエディターフックが入っています。赤いリロード表示のあるスイッチはスクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `keep_editoronly_longer` / `io.github.ykysnk.vrcfury-disabler.keep_editoronly_longer` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/KeepEditorOnlyLongerPatch.cs` |
| パッチクラス | `KeepEditorOnlyLongerPatch.SkipKeepEditorOnlyLonger` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VrcsdkFixes.KeepEditorOnlyComponentsLongerHook.Init` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [パラメーターコンプレッサーを無効にする](./Parameter-Compressor.md)
- [VRCConstraints への自動変換を無効にする](./Upgrade-To-VRC-Constraints.md)
- [SPS 触覚の自動アップグレードを無効にする](./Auto-Upgrade-SPS.md)
- [バウンディングボックスの自動修正を無効にする](./Bounding-Box-Fix.md)
- [ディスクリプターコライダーの自動修正を無効にする](./Original-Contacts-Fix.md)
- [一時ビルドファイルの自動削除を無効にする](./Avatar-Preprocess-Cleanup.md)
- [SDK 警告の自動抑制を無効にする](./Suppress-SDK-Warnings.md)
- [Unity 設定の自動変更を無効にする](./Sane-Unity-Settings.md)
- [プレイモード設定の自動変更を無効にする](./Playmode-Settings.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
