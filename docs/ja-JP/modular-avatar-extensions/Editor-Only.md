# Editor Only

**MAEX Editor Only** はエディター専用ヘルパーオブジェクトをマークし、そのボーンプロキシとコンストレイントをビルドから削除します。

**Add Component &gt; Modular Avatar EX &gt; MAEX Editor Only** から追加します。

![MAEX Editor Only インスペクター](/modular-avatar-extensions/editor-only.png)

コンポーネントにはフィールドがなく、情報ボックスのみがあります: *「このオブジェクトはエディター専用としてマークされ、すべてのボーンプロキシとコンストレイントが削除されます。このオブジェクトをビルド中に削除したい場合は、タグを 'EditorOnly' に変更してください。」*

**ビルド時の動作**

`EditorOnlyPass` は **Generating** フェーズで Modular Avatar の前に実行されます。アバタールートの下にあるすべての **MAEX Editor Only**（非アクティブなオブジェクトを含む）について、同じ GameObject から以下のコンポーネントを削除します:

- Modular Avatar の `ModularAvatarBoneProxy`
- このパッケージのコンストレイントラッパー（`ModularAvatarExtensionsConstraintBase`）
- VRChat SDK が存在する場合の VRChat コンストレイントコンポーネント（`VRCConstraintBase`）
- Unity の組み込みコンストレイントなどの Unity コンストレイントコンポーネント（`IConstraint`）

パスは GameObject、その子、レンダラーを削除せず、タグも変更しません。オブジェクトをビルドから削除したい場合は、オブジェクトに `EditorOnly` タグを追加してください。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
