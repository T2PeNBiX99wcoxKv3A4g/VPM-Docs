# 一時ビルドファイルの自動削除を無効にする

**一時ビルドファイルの自動削除を無効にする** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

アップロード前と再生モード開始前に、VRCFury は開いているアバターがまだ使っているフォルダーを残しつつ、Packages/com.vrcfury.temp 配下の古い一時ビルド出力と不要な SPS シェーダーキャッシュを整理します。

## スイッチを有効にしたときの動作

その整理をスキップしますが、デバッグコピーとビルドレポートは実行されます。

`Editor/Patches/AvatarPreprocessCleanupPatch.cs`（`AvatarPreprocessCleanupPatch.SkipAvatarPreprocessCleanup`）が `VF.Service.CleanTmpDirService.Cleanup` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

一時ビルドファイルとシェーダーキャッシュがディスク上に溜まり続け、古い出力でプロジェクトが重くなることがあります。ビルドされるアバター自体は変わりません。

## 使うべき場面

このカードには自動アップグレードのスイッチと VRCFury のエディターフックが入っています。赤いリロード表示のあるスイッチはスクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `avatar_preprocess_cleanup` / `io.github.ykysnk.vrcfury-disabler.avatar_preprocess_cleanup` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/AvatarPreprocessCleanupPatch.cs` |
| パッチクラス | `AvatarPreprocessCleanupPatch.SkipAvatarPreprocessCleanup` |
| 対象の VRCFury クラスとメソッド | `VF.Service.CleanTmpDirService.Cleanup` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [パラメーターコンプレッサーを無効にする](./Parameter-Compressor.md)
- [VRCConstraints への自動変換を無効にする](./Upgrade-To-VRC-Constraints.md)
- [SPS 触覚の自動アップグレードを無効にする](./Auto-Upgrade-SPS.md)
- [バウンディングボックスの自動修正を無効にする](./Bounding-Box-Fix.md)
- [ディスクリプターコライダーの自動修正を無効にする](./Original-Contacts-Fix.md)
- [SDK 警告の自動抑制を無効にする](./Suppress-SDK-Warnings.md)
- [Unity 設定の自動変更を無効にする](./Sane-Unity-Settings.md)
- [プレイモード設定の自動変更を無効にする](./Playmode-Settings.md)
- [EditorOnly 削除の遅延を無効にする](./Keep-Editoronly-Longer.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
