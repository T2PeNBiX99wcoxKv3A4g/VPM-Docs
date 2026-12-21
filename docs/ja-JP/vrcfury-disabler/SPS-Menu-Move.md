# SPS メニュー移動を無効にする

**SPS メニュー移動を無効にする** は VRCFury Disabler の **メニュー・アセット・物理** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury はアバタービルドのたびに、SPS を使っていなくてもルートの Holes・Sockets・SPS メニューを SPS メニューへ移動し、アイコンを独自アイコンで上書きし、レガシー触覚がある場合は SPS Legacy Mode トグルを追加します。

## スイッチを有効にしたときの動作

その SPS メニュー移動とアイコン上書きをすべてスキップします。

`Editor/Patches/SpsMenuMovePatch.cs`（`SpsMenuMovePatch.SkipSpsMenuMove`）が `VF.Service.SpsOptionsService.MoveMenus` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

Holes／Sockets／SPS フォルダーとアイコンはそのまま残り、無関係な Holes／Sockets フォルダーも安全ですが、SPS を使っている場合に生成された Holes／Sockets がルートに残り、Legacy Mode トグルも自動追加されなくなります。

## 使うべき場面

このカードは VRCFury がビルド済みアバターやシーンで処理するメニュー、テクスチャ、オーディオ、物理、デバッグ補助、SPS メニュー処理を扱います。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `sps_menu_move` / `io.github.ykysnk.vrcfury-disabler.sps_menu_move` |
| UI カード | メニュー・アセット・物理 (`assets`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/SpsMenuMovePatch.cs` |
| パッチクラス | `SpsMenuMovePatch.SkipSpsMenuMove` |
| 対象の VRCFury クラスとメソッド | `VF.Service.SpsOptionsService.MoveMenus` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [PhysBone の isAnimated 自動設定を無効にする](./Fix-Animated-Physbones.md)
- [パーティクルシステムの自動修正を無効にする](./Fix-Particle-Systems.md)
- [アバターオーディオの自動修正を無効にする](./Fix-Audio.md)
- [メニューアイコンの自動最適化を無効にする](./Fix-Menu-Icon-Textures.md)
- [ミップマップストリーミングの自動修正を無効にする](./Fix-Mipmap-Streaming.md)
- [デバッグパラメーターの自動追加を無効にする](./Add-Debug-Parameter.md)
- [追加ギズモの自動非表示を無効にする](./Hide-Annoying-Gizmos.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
