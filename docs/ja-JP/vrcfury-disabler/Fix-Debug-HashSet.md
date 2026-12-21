# アバターのデバッグハッシュ重複を修正

**アバターのデバッグハッシュ重複を修正** は VRCFury Disabler の **修正** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

RebuildDebugHashes はリストを消去せずに avatar.animationHashSet へステートハッシュを追加し続けるため、テストビルドや再生を繰り返すと重複が増え、ディスクリプターの保存データが膨らみます。

## スイッチを有効にしたときの動作

同じステートマップを再構築する前に既存のデバッグハッシュを消去し、重複項目を除去します。

`Editor/Patches/FixDebugHashSetPatch.cs`（`FixDebugHashSetPatch.RebuildDebugHashes`）が `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes` をパッチします。プレフィックスとポストフィックスが元のメソッドの前後でデータを修復します。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

デバッグパネルのステート対応は正しく保たれ、古い重複と不要なデータ肥大だけを取り除きます。ランタイム動作は変わりません。

## 使うべき場面

このカードには、VRCFury のエッジケースな動作を変えるロジック修正や限定的なスキップが含まれます。ビルド結果が通常と異なる場合があるため影響をよく確認してください。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_debug_hashset` / `io.github.ykysnk.vrcfury-disabler.fix_debug_hashset` |
| UI カード | 修正 (`fixes`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixDebugHashSetPatch.cs` |
| パッチクラス | `FixDebugHashSetPatch.RebuildDebugHashes` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FinalizeAvatarDescriptorService.RebuildDebugHashes` |
| パッチの種類 | プレフィックス＋ポストフィックス修復 |

## 関連スイッチ

同じカードの他のスイッチ:

- [Gesture パラメータを使うレイヤーを Gesture に保持](./Fix-Gesture-Parameter-Layers.md)
- [.dup. を含むメニューフォルダ名の解析を修正](./Fix-Menu-Dup-Folder.md)
- [SPS 使用時のみ SPS メニューを移動](./SPS-Menu-Move-Only-When-Used.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
