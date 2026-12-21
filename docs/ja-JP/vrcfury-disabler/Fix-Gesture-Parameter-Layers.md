# Gesture パラメータを使うレイヤーを Gesture に保持

**Gesture パラメータを使うレイヤーを Gesture に保持** は VRCFury Disabler の **修正** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

FixGestureFxConflict はクリップの binding タイプ（Muscle・AAP・FX）だけを見るため、FX プロパティのみを動かす Gesture レイヤーは、transition・BlendTree・state パラメータ・Parameter Driver が Gesture controller のパラメータに依存していても FX に誤配置されたレイヤーとみなされ、丸ごと FX に移動されます。

## スイッチを有効にしたときの動作

移動前にレイヤーが参照するすべてのパラメータも確認し、Gesture controller で宣言されたパラメータを参照している場合は Gesture と FX の両方に保持します。パラメータ処理と behaviour は Gesture に、FX binding は FX に残します。

`Editor/Patches/FixMasksServicePatch.cs`（`FixMasksServicePatch.KeepGestureParameterLayers`）が `VF.Service.FixMasksService.FixGestureFxConflict` をパッチします。トランスパイラがメソッドの IL を書き換え、全体的な処理内容は維持します。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

Gesture のパラメータを参照・変更する Gesture レイヤーがパラメータへのアクセスを失わずに Gesture で動作し続けます。本当に FX 専用のレイヤーは従来どおり FX に移動します。

## 使うべき場面

このカードには、VRCFury のエッジケースな動作を変えるロジック修正や限定的なスキップが含まれます。ビルド結果が通常と異なる場合があるため影響をよく確認してください。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_gesture_parameter_layers` / `io.github.ykysnk.vrcfury-disabler.fix_gesture_parameter_layers` |
| UI カード | 修正 (`fixes`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixMasksServicePatch.cs` |
| パッチクラス | `FixMasksServicePatch.KeepGestureParameterLayers` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FixMasksService.FixGestureFxConflict` |
| パッチの種類 | トランスパイラ |

## 関連スイッチ

同じカードの他のスイッチ:

- [アバターのデバッグハッシュ重複を修正](./Fix-Debug-HashSet.md)
- [.dup. を含むメニューフォルダ名の解析を修正](./Fix-Menu-Dup-Folder.md)
- [SPS 使用時のみ SPS メニューを移動](./SPS-Menu-Move-Only-When-Used.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
