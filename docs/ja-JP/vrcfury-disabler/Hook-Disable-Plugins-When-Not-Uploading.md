# Block upload callbacks during test builds を無効化

**Block upload callbacks during test builds を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

アップロード以外のテスト中は Poiyomi、Liltoon、UdonSharp、SDK のアップロードコールバックを抑止します。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.DisablePluginsWhenNotUploadingHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

サードパーティツールの更新や修正が効かず、テストビルドで余計なアップロードコールバックが走る場合があります。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_disable_plugins_when_not_uploading` / `io.github.ykysnk.vrcfury-disabler.hook_disable_plugins_when_not_uploading` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.DisablePluginsWhenNotUploadingHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [Gesture Manager player ID override fix を無効化](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [Gesture Manager advanced contacts fix を無効化](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [Thry auto-anchor guard を無効化](./Hook-Thry-Auto-Anchor.md)
- [Wholesome SPS Configurator UI fix を無効化](./Hook-Wholesome-SPS-Configurator.md)
- [CommonTXL player limit fix を無効化](./Hook-Fix-TXL-Player-Limit.md)
- [AudioLink Play Mode refresh を無効化](./Hook-Audio-Link-Play-Mode-Refresh.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
