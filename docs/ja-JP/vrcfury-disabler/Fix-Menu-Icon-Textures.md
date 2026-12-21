# メニューアイコンの自動最適化を無効にする

**メニューアイコンの自動最適化を無効にする** は VRCFury Disabler の **メニュー・アセット・物理** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury はメニューアイコンを最大 256x256 に縮小し、圧縮を有効にし、インポーター既定値を直す必要があればテクスチャを複製し、壊れたアイコンを削除して VRChat のチェックを通します。

## スイッチを有効にしたときの動作

元のアイコンテクスチャとインポート設定をそのまま残します。

`Editor/Patches/FixMenuIconTexturesPatch.cs`（`FixMenuIconTexturesPatch.SkipFixMenuIconTextures`）が `VF.Service.FixMenuIconTexturesService.Apply` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

大きすぎるアイコンや未圧縮のアイコンは VRChat のアップロード検証に拒否されることがあり、壊れたアイコンも残りますが、元のテクスチャは変更されません。

## 使うべき場面

このカードは VRCFury がビルド済みアバターやシーンで処理するメニュー、テクスチャ、オーディオ、物理、デバッグ補助、SPS メニュー処理を扱います。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_menu_icon_textures` / `io.github.ykysnk.vrcfury-disabler.fix_menu_icon_textures` |
| UI カード | メニュー・アセット・物理 (`assets`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixMenuIconTexturesPatch.cs` |
| パッチクラス | `FixMenuIconTexturesPatch.SkipFixMenuIconTextures` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FixMenuIconTexturesService.Apply` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [PhysBone の isAnimated 自動設定を無効にする](./Fix-Animated-Physbones.md)
- [パーティクルシステムの自動修正を無効にする](./Fix-Particle-Systems.md)
- [アバターオーディオの自動修正を無効にする](./Fix-Audio.md)
- [ミップマップストリーミングの自動修正を無効にする](./Fix-Mipmap-Streaming.md)
- [デバッグパラメーターの自動追加を無効にする](./Add-Debug-Parameter.md)
- [追加ギズモの自動非表示を無効にする](./Hide-Annoying-Gizmos.md)
- [SPS メニュー移動を無効にする](./SPS-Menu-Move.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
