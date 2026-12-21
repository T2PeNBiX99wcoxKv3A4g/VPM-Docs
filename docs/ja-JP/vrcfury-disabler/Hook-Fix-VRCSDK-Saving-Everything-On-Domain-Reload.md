# Stop SDK SaveAssets on domain reload を無効化

**Stop SDK SaveAssets on domain reload を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

ドメインリロード時の SDK 音声設定から SaveAssets 呼び出しを除去します。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

VRCFury Avatar で、このパッチが直していた SDK Avatar の不具合が再発する可能性があります。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_fix_vrcsdk_saving_everything_on_domain_reload` / `io.github.ykysnk.vrcfury-disabler.hook_fix_vrcsdk_saving_everything_on_domain_reload` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.VrcsdkFixes.FixVrcsdkSavingEverythingOnDomainReloadHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [Unity constraint auto-conversion を無効化](./Hook-Constraint-Upgrade.md)
- [Cache dynamics parameter lookup を無効化](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [Disable collider update in Play Mode を無効化](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [Collider mirroring fix を無効化](./Hook-Fix-Collider-Mirroring.md)
- [Contact manager stopwatch null fix を無効化](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [Contact performance EditorOnly filter を無効化](./Hook-Fix-Contact-Performance-Stats.md)
- [Contact race crash fix を無効化](./Hook-Fix-Contacts-Crash.md)
- [Material contact player ID fix を無効化](./Hook-Fix-Material-Contact-Player-Ids.md)
- [Animator not playing warning fix を無効化](./Hook-Fix-Not-Playing-Warning.md)
- [Overlapping contact receiver fix を無効化](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [Pending contact receiver fix を無効化](./Hook-Fix-Pending-Contact-Receiver.md)
- [Dynamics first-play reset fix を無効化](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [Non-English locale crash fix を無効化](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [XR settings saving fix を無効化](./Hook-Fix-XR-Settings-Saving.md)
- [Suppress Amplitude errors を無効化](./Hook-Suppress-Amplitude-Errors.md)
- [SDK validation whitelist を無効化](./Hook-Whitelist-Patch.md)
- [Parallel import settings fix を無効化](./Hook-Fix-Parallel-Import-Settings.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
