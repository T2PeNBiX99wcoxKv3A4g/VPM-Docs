# .dup. を含むメニューフォルダ名の解析を修正

**.dup. を含むメニューフォルダ名の解析を修正** は VRCFury Disabler の **修正** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は .dup. を含むメニューフォルダー名をすべて重複フォルダーの番号として扱うため、Gear.dup.Backup のような通常名で FormatException、A.dup.-1 のような負数で IndexOutOfRangeException が発生しビルドが中断します。

## スイッチを有効にしたときの動作

.dup. の後に 0 以上の整数が続く場合のみ重複構文として扱い、それ以外は通常のフォルダー名として扱います。

`Editor/Patches/MenuManagerPatch.cs`（`MenuManagerPatch.GetSubmenu`）が `VF.Utils.MenuManager.GetSubmenu` をパッチします。トランスパイラがメソッドの IL を書き換え、全体的な処理内容は維持します。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

.dup. を含む通常名でクラッシュしなくなり、有効な .dup.0/.dup.1 構文はこれまでどおり動作します。

## 使うべき場面

このカードには、VRCFury のエッジケースな動作を変えるロジック修正や限定的なスキップが含まれます。ビルド結果が通常と異なる場合があるため影響をよく確認してください。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_menu_dup_folder` / `io.github.ykysnk.vrcfury-disabler.fix_menu_dup_folder` |
| UI カード | 修正 (`fixes`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/MenuManagerPatch.cs` |
| パッチクラス | `MenuManagerPatch.GetSubmenu` |
| 対象の VRCFury クラスとメソッド | `VF.Utils.MenuManager.GetSubmenu` |
| パッチの種類 | トランスパイラ |

## 関連スイッチ

同じカードの他のスイッチ:

- [Gesture パラメータを使うレイヤーを Gesture に保持](./Fix-Gesture-Parameter-Layers.md)
- [アバターのデバッグハッシュ重複を修正](./Fix-Debug-HashSet.md)
- [SPS 使用時のみ SPS メニューを移動](./SPS-Menu-Move-Only-When-Used.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
