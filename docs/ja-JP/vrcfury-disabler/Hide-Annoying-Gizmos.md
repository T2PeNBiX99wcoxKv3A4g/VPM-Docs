# 追加ギズモの自動非表示を無効にする

**追加ギズモの自動非表示を無効にする** は VRCFury Disabler の **メニュー・アセット・物理** カードにあるスイッチです。既定ではオフで、ユーザーごとの `EditorPrefs` に保存され、VRCFury に対するオプトインの Harmony パッチとして実装されています。

## 通常の VRCFury の動作

VRCFury は新しく追加したコンタクト・ライト・PhysBone に VRCFuryHideGizmoUnlessSelected を付け、オブジェクトを選択するまでシーン上のギズモを隠します。

## スイッチを有効にしたときの動作

その補助コンポーネントを追加しません。

`Editor/Patches/HideAnnoyingGizmosPatch.cs`（`HideAnnoyingGizmosPatch`）が `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents` をパッチします。プレフィックスが `false` を返し、元の VRCFury メソッドを完全にスキップします。 共有の `Loader` が設定変更のたびにパッチを適用し、スイッチをオフにするとパッチが解除されて VRCFury の通常の動作に戻ります。

スイッチがオフ（既定）のとき、これらのパッチは適用されず、VRCFury は上で説明した通常の動作を維持します。

## 影響とリスク

追加されたコンタクト・ライト・PhysBone のギズモがシーンビューに表示されて見づらくなることがありますが、実行時の動作やビルド結果は変わりません。必要なら手動で非表示にするかコンポーネントを削除してください。

## 使うべき場面

このカードは VRCFury がビルド済みアバターやシーンで処理するメニュー、テクスチャ、オーディオ、物理、デバッグ補助、SPS メニュー処理を扱います。

- 通常の動作がアバターやワークフローで具体的な問題を引き起こし、上の「有効時」の動作で解決でき、このページの影響を許容できる場合に有効にしてください。
- 通常の VRCFury ビルドではオフのままにし、影響が現れたらオフに戻してください。無効にすると VRCFury の通常の動作に戻ります（スクリプトリロードが必要なスイッチはリロード後に反映されます）。

## 技術的な詳細

| 項目 | 内容 |
| --- | --- |
| トグル ID | `hide_annoying_gizmos` / `io.github.ykysnk.vrcfury-disabler.hide_annoying_gizmos` |
| UI カード | メニュー・アセット・物理 (`assets`) |
| 既定の状態 | オフ |
| スクリプトのリロード | 不要 |
| パッチファイル | `Editor/Patches/HideAnnoyingGizmosPatch.cs` |
| パッチクラス | `HideAnnoyingGizmosPatch` |
| 対象の VRCFury クラスとメソッド | `VF.Service.HideAnnoyingGizmosService.CollectExistingComponents`, `VF.Service.HideAnnoyingGizmosService.HideAddedComponents` |
| パッチの種類 | プレフィックスによるスキップ |

## 関連スイッチ

同じカードの他のスイッチ:

- [PhysBone の isAnimated 自動設定を無効にする](./Fix-Animated-Physbones.md)
- [パーティクルシステムの自動修正を無効にする](./Fix-Particle-Systems.md)
- [アバターオーディオの自動修正を無効にする](./Fix-Audio.md)
- [メニューアイコンの自動最適化を無効にする](./Fix-Menu-Icon-Textures.md)
- [ミップマップストリーミングの自動修正を無効にする](./Fix-Mipmap-Streaming.md)
- [デバッグパラメーターの自動追加を無効にする](./Add-Debug-Parameter.md)
- [SPS メニュー移動を無効にする](./SPS-Menu-Move.md)

関連項目: [概要](./Overview.md) · [インターフェース](./Interface.md) · [リロード](./Reloading.md)
