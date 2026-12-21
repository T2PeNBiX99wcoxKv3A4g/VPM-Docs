# InputField validate during refresh fix を無効化

**InputField validate during refresh fix を無効化** は VRCFury Disabler の **自動アップグレードとフック** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

AssetDatabase 更新中の InputField.OnValidate を止め、内部警告を防ぎます。

## スイッチを有効にしたときの動作

スクリプトリロード時にこの VRCFury フックは初期化されません。

`Editor/Patches/VFInitFilterPatch.cs`（`VFInitFilterPatch.SkipDisabledHook`）が `VF.Hooks.VFInitHook.IsValid` をパッチします。このスイッチがオンの間、プレフィックスはフッククラス `VF.Hooks.UnityFixes.InputFieldOnValidateDuringRefreshHook` に対して `false` を返すため、次回スクリプト読み込み時に VRCFury はそのフックを初期化しません。フックの初期化は読み込み時に行われるため、このスイッチはスクリプトリロードが必要と表示されます。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

Unity エディターのメニューや UI が元の動作に戻り、VRCFury の UI 利便性と修正が失われます。

## 使うべき場面

これは Unity UI の単一の **自動アップグレードとフック** カードをドキュメント用に分割したサブグループです。各逐フックスイッチは既定でオフで、赤いリロード表示があり、スクリプトリロード後に反映されます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hook_input_field_on_validate_during_refresh` / `io.github.ykysnk.vrcfury-disabler.hook_input_field_on_validate_during_refresh` |
| UI カード | 自動アップグレードとフック (`hooks`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 必要 |
| パッチファイル | `Editor/Patches/VFInitFilterPatch.cs` |
| パッチクラス | `VFInitFilterPatch.SkipDisabledHook` |
| 対象の VRCFury クラスとメソッド | `VF.Hooks.VFInitHook.IsValid` → `VF.Hooks.UnityFixes.InputFieldOnValidateDuringRefreshHook` |
| パッチの種類 | フックフィルタープレフィックス |

## 関連スイッチ

同じフックサブグループの他のスイッチ:

フックのグループ分けは、Unity UI の単一の **自動アップグレードとフック** カードをドキュメント上で分割したものです。すべての逐フックスイッチはその 1 つのカードにあります。

- [VRCFury editor menus を無効化](./Hook-Editor-Menu.md)
- [Avatar Add Component menu cleanup を無効化](./Hook-Avatar-Component-Menu.md)
- [Compact collapsed inspector headers を無効化](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [Cache BlendTree editor ranges を無効化](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [Animator layer scroll fix を無効化](./Hook-Fix-Animator-Layer-Scroll.md)
- [BlendTree parameter sync optimization を無効化](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [Focus Project on asset ping を無効化](./Hook-Focus-Project-On-Asset-Ping.md)
- [Open sub-asset clip in Animation window を無効化](./Hook-Open-Animation-Clip.md)
- [Prevent state drag in live link を無効化](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [Release disposed list binding fix を無効化](./Hook-Release-Disposed-List-Binding.md)
- [SPS selection outline filter を無効化](./Hook-SPS-Selection-Outline.md)
- [Animator preview in Play Mode fix を無効化](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [Duplicate Animator window fix を無効化](./Hook-Fix-Dup-Animator-Window.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
