# 進捗更新を最適化

**進捗更新を最適化** は VRCFury Disabler の **最適化** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

ビルドアクションごとに進捗ウィンドウの文字・バーを更新し、進捗ログを 1 行書き出すため、数千アクションのビルドでは数千回の UI 再描画とログ出力が発生します。

## スイッチを有効にしたときの動作

進捗 UI とログの更新を毎秒約 20 回に制限しつつ、0% と 100% は必ず表示します。独自 VRCFury ウィンドウと書き換え後の Unity 標準進捗バーの両方で動作します。

`Editor/Patches/OptimizeProgressUpdatesPatch.cs`, `Editor/Patches/ProgressThrottle.cs`（`OptimizeProgressUpdatesPatch.ThrottleProgressWindowUpdates`）が `VF.VRCFProgressWindow.Progress`, `ProgressWindowRewriteUtility.ProgressReplace` をパッチします。プレフィックスが中間の呼び出しを間引いて更新頻度を制限します。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

速いビルドステップ中の UI 負荷とログの氾濫を減らします。途中の進捗メッセージは省略されることがありますが、最終進捗とビルド結果は変わりません。

## 使うべき場面

このカードはパフォーマンス用のスイッチです。ビルド結果は通常の VRCFury と一致するはずで、ビルド時間、エディターの負荷、コンソールのノイズを減らすために有効にできます。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `optimize_progress_updates` / `io.github.ykysnk.vrcfury-disabler.optimize_progress_updates` |
| UI カード | 最適化 (`optimize`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/OptimizeProgressUpdatesPatch.cs`, `Editor/Patches/ProgressThrottle.cs` |
| パッチクラス | `OptimizeProgressUpdatesPatch.ThrottleProgressWindowUpdates` |
| 対象の VRCFury クラスとメソッド | `VF.VRCFProgressWindow.Progress`, `ProgressWindowRewriteUtility.ProgressReplace` |
| パッチの種類 | プレフィックスによる間引き |

## 関連スイッチ

同じカードの他のスイッチ:

- [コントローラー名の重複排除を最適化](./Optimize-Controller-Name-Dedup.md)
- [アニメーションバインディングレポートを無効にする](./Disable-Animation-Binding-Report.md)
- [型指定コンポーネント検索を最適化](./Optimize-Get-Component.md)
- [シェーダープロパティキャッシュを最適化](./Optimize-Shader-Property-Cache.md)
- [保存前検証を最適化](./Optimize-PreSave-Verifier.md)
- [メニューパスの分割を最適化](./Optimize-Menu-Path-Split.md)
- [生成アセットのファイル名処理を最適化](./Optimize-Asset-Filename.md)
- [Gizmo 選択更新を最適化](./Optimize-Gizmo-Selection.md)
- [BlendShape 名一覧を最適化](./Optimize-Blendshape-Names.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
