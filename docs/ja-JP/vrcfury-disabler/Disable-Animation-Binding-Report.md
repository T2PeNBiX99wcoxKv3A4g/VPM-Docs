# アニメーションバインディングレポートを無効にする

**アニメーションバインディングレポートを無効にする** は VRCFury Disabler の **最適化** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

エディタービルド時（正式アップロード時を除く）に、VRCFury はすべてのコントローラー・ステート・クリップ・ランタイムドライバーを走査し、アニメーション対象オブジェクトへ VRCFuryDebugInfo コンポーネントを追加し、バインディング変更ビルドレポートを書き出します。

## スイッチを有効にしたときの動作

その収集・記録・デバッグコンポーネント追加・レポート書き出しをすべてスキップします。

`Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs`（`AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording`）が `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

エディター／テストビルドが速くなり、余分なデバッグコンポーネントも付かなくなります。Inspector の「何がこれを動かしているか」表示とビルドレポートの該当節は出なくなりますが、ビルドされたアバターと VRChat へのアップロードには影響しません。

## 使うべき場面

このカードはパフォーマンス用のスイッチです。ビルド結果は通常の VRCFury と一致するはずで、ビルド時間、エディターの負荷、コンソールのノイズを減らすために有効にできます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `disable_animation_binding_report` / `io.github.ykysnk.vrcfury-disabler.disable_animation_binding_report` |
| UI カード | 最適化 (`optimize`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/AnimationBindingReportServicePatch.cs`, `Editor/Patches/AvatarBindingStateServicePatch.cs` |
| パッチクラス | `AnimationBindingReportServicePatch`, `AvatarBindingStateServicePatch.SkipChangeRecording` |
| 対象の VRCFury クラスとメソッド | `VF.Service.AnimationBindingReportService.AddAnimationSources`, `VF.Service.AnimationBindingReportService.AddChange`, `VF.Service.AnimationBindingReportService.WriteTo`, `VF.Service.AvatarBindingStateService.get_RecordChanges` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [コントローラー名の重複排除を最適化](./Optimize-Controller-Name-Dedup.md)
- [進捗更新を最適化](./Optimize-Progress-Updates.md)
- [型指定コンポーネント検索を最適化](./Optimize-Get-Component.md)
- [シェーダープロパティキャッシュを最適化](./Optimize-Shader-Property-Cache.md)
- [保存前検証を最適化](./Optimize-PreSave-Verifier.md)
- [メニューパスの分割を最適化](./Optimize-Menu-Path-Split.md)
- [生成アセットのファイル名処理を最適化](./Optimize-Asset-Filename.md)
- [Gizmo 選択更新を最適化](./Optimize-Gizmo-Selection.md)
- [BlendShape 名一覧を最適化](./Optimize-Blendshape-Names.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
