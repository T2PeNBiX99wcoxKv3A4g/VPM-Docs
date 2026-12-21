# Unity wake-up exception fix を無効化

**Unity wake-up exception fix を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

空の Animator を開いた後のリロードで起きる Unity 内部例外を修正します。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.UnityFixes.FixUnityWakeUpExceptionHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

このパッチが直していた Unity エディターの不具合が再発するか、VRCFury の書き込み中に余計なポストプロセッサが動く場合があります。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_fix_unity_wake_up_exception` / `io.github.ykysnk.vrcfury-disabler.hook_fix_unity_wake_up_exception` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.FixUnityWakeUpExceptionHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [Disable prefab Auto-Save を無効化](./Hook-Disable-Auto-Save.md)
- [Block conflicting package imports を無効化](./Hook-Do-Not-Import-Bad-Packages.md)
- [Editor font atlas fix を無効化](./Hook-Fix-Editor-Font-Atlas.md)
- [Fix missing VRCFury scripts を無効化](./Hook-Fix-Missing-Scripts.md)
- [Null transform access warning fix を無効化](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [Skip postprocessors for VRCFury writes を無効化](./Hook-Skip-Asset-Postprocessors-For-Vrcf-Asset-Writes.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
