# PhysBone の isAnimated 自動設定を無効にする

**PhysBone の isAnimated 自動設定を無効にする** は VRCFury Disabler の **メニュー・アセット・物理** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

Humanoid ボーンやアバタールートに配置された PhysBone はアニメーションで動かされても VRChat が追従し続けるよう、VRCFury が isAnimated を有効にします。

## スイッチを有効にしたときの動作

isAnimated を作成時の値のまま残します。

`Editor/Patches/FixAnimatedPhysbonesPatch.cs`（`FixAnimatedPhysbonesPatch.SkipFixAnimatedPhysbones`）が `VF.Service.FixAnimatedPhysbonesService.Apply` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

アニメーションする Humanoid ボーン上の PhysBone が VRChat で動きに追従しなかったり、正しく衝突しなかったりすることがあります。isAnimated を自分で管理する場合だけ無効にしてください。

## 使うべき場面

このカードは VRCFury がビルド済みアバターやシーンで処理するメニュー、テクスチャ、オーディオ、物理、デバッグ補助、SPS メニュー処理を扱います。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `fix_animated_physbones` / `io.github.ykysnk.vrcfury-disabler.fix_animated_physbones` |
| UI カード | メニュー・アセット・物理 (`assets`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/FixAnimatedPhysbonesPatch.cs` |
| パッチクラス | `FixAnimatedPhysbonesPatch.SkipFixAnimatedPhysbones` |
| 対象の VRCFury クラスとメソッド | `VF.Service.FixAnimatedPhysbonesService.Apply` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [パーティクルシステムの自動修正を無効にする](./Fix-Particle-Systems.md)
- [アバターオーディオの自動修正を無効にする](./Fix-Audio.md)
- [メニューアイコンの自動最適化を無効にする](./Fix-Menu-Icon-Textures.md)
- [ミップマップストリーミングの自動修正を無効にする](./Fix-Mipmap-Streaming.md)
- [デバッグパラメーターの自動追加を無効にする](./Add-Debug-Parameter.md)
- [追加ギズモの自動非表示を無効にする](./Hide-Annoying-Gizmos.md)
- [SPS メニュー移動を無効にする](./SPS-Menu-Move.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
