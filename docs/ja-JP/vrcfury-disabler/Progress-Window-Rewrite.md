# VRCFury の進捗ウィンドウを無効にする

**VRCFury の進捗ウィンドウを無効にする** は VRCFury Disabler の **進捗ウィンドウ** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury はアバターとワールドのビルド中に独自の進捗ポップアップを開き、各ステップごとに再描画します。

## スイッチを有効にしたときの動作

そのポップアップを作成せず、Unity 標準の進捗バーとコンソールログに進捗を表示し、終了時にバーを消去します。

`Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs`（`VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch`）が `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process` をパッチします。トランスパイラがメソッドの IL を書き換え、全体的な処理内容は維持します。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

独自ウィンドウのフォーカス問題、リーク、アップロード停止を避けられます。ビルド結果は変わりません。バッチモードでは表示されません。

## 使うべき場面

このカードは VRCFury のビルド時進捗 UI（とログ）だけに影響し、ビルドされるアバターやワールドは変わりません。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

> **メモ:** アバターおよびワールドのビルド時に VRCFury の独自進捗ウィンドウを削除します。元のウィンドウがリークする場合やアップロードの障害になる場合は有効にしてください。変更は次回のビルドから適用されます。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `progress-window-rewrite` / `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite` |
| UI カード | 進捗ウィンドウ (`window`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/VRCFuryBuilderPatch.cs`, `Editor/Patches/ApplyVrcfuryHookPatch.cs` |
| パッチクラス | `VRCFuryBuilderPatch`, `ApplyVrcfuryHookPatch` |
| 対象の VRCFury クラスとメソッド | `VF.Builder.VRCFuryBuilder.Run`, `VF.Builder.VRCFuryBuilder nested UpdateProgress(float, string)`, `VF.Hooks.ApplyVrcfuryHook.Process` |
| パッチの種類 | トランスパイラ |

## 関連スイッチ

このカードに他のスイッチはありません。

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
