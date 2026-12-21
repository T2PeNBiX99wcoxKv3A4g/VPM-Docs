# SPS 使用時のみ SPS メニューを移動

**SPS 使用時のみ SPS メニューを移動** は VRCFury Disabler の **修正** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

SpsOptionsService.MoveMenus はすべてのアバタービルドで実行され、VRCFury の SPS プラグ・ソケット・SPS Options コンポーネントがないアバターでも、ルートの Holes・Sockets・SPS メニューを SPS メニューへ移動し、SPS アイコンを上書きします。

## スイッチを有効にしたときの動作

VRCFuryHapticPlug・VRCFuryHapticSocket・SPS Options フィーチャーがない場合はメニュー移動とアイコン設定をスキップし、SPS を使用するビルドでは従来どおり移動と Legacy Mode を処理します。

`Editor/Patches/SpsMenuMovePatch.cs`（`SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed`）が `VF.Service.SpsOptionsService.MoveMenus` をパッチします。プレフィックスは特定の条件でのみ元の VRCFury メソッドをスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

SPS を使わないアバターでは無関係な Holes・Sockets・SPS メニューやアイコンを触りません。SPS コンポーネントがあるアバターは従来どおりメニューが生成・移動されます。

## 使うべき場面

このカードには、VRCFury のエッジケースな動作を変えるロジック修正や限定的なスキップが含まれます。ビルド結果が通常と異なる場合があるため影響をよく確認してください。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `sps_menu_move_only_when_used` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move_only_when_used` |
| UI カード | 修正 (`fixes`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/SpsMenuMovePatch.cs` |
| パッチクラス | `SpsMenuMovePatch.MoveSpsMenusOnlyWhenUsed` |
| 対象の VRCFury クラスとメソッド | `VF.Service.SpsOptionsService.MoveMenus` |
| パッチの種類 | 条件付きプレフィックススキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [Gesture パラメータを使うレイヤーを Gesture に保持](./Fix-Gesture-Parameter-Layers.md)
- [アバターのデバッグハッシュ重複を修正](./Fix-Debug-HashSet.md)
- [.dup. を含むメニューフォルダ名の解析を修正](./Fix-Menu-Dup-Folder.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
