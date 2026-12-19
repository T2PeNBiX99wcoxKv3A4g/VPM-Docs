# MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude インスペクター](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** は、付いているオブジェクトを d4rk Avatar Optimizer が最適化しないようにマークします。コンポーネント、インスペクター、パッチは、プロジェクトに d4rk Avatar Optimizer パッケージ（`d4rkpl4y3r.d4rkavataroptimizer`）がインストールされている場合にのみコンパイルされ、`MAEX_D4RK_AVATAR_OPTIMIZER` が定義されます。コンポーネントに設定はありません。

インスペクターには情報ボックスが 1 つ表示されます:

> このオブジェクトは d4rk Avatar Optimizer から除外されます。

## 除外の仕組み

- パッケージは、Harmony パッチローダー `Loader`（修飾名 `io.github.ykysnk.modular-avatar-extensions.patches`、表示名 **Modular Avatar Extensions Patches**）を通じて Harmony パッチ `D4RkAvatarOptimizerPatches` を登録します。パッチは `MAEX_D4RK_AVATAR_OPTIMIZER` が定義されている場合にのみ読み込まれます。
- パッチは `d4rkAvatarOptimizer.GetAllExcludedTransforms` をプレフィックスします。最適化ツールのキャッシュされた除外セット（その `cache_GetAllExcludedTransforms` フィールド）がすでに存在する場合、パッチはそのキャッシュを返します。それ以外の場合はリバースパッチを通じて元のメソッドを呼び出し、最適化ツールのトランスフォームの下にあるすべての `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` を非アクティブなオブジェクトも含めて見つけ、返す前に各コンポーネントの `Transform` とそのすべての子孫を除外セットに追加します。
- マークされたオブジェクトのすべての子孫も追加されるため、コンポーネントを残したい最も上位のオブジェクトに配置すると、そのオブジェクトとその下のすべてが除外されます。
- このページの他のコンポーネントとは違い、`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` は `DontDestroyOnBuild` をオーバーライドして `true` を返すので、ビルド終了時のパッケージのクリーンアップ手順では削除されません。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
