# MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key インスペクター](/modular-avatar-extensions/extra-data-with-shape-key.png)

このコンポーネントは **MAEX Icon Generator Of Reference** 用のシェイプキー値を保存します。並べ替え可能な一覧 **Shape Key Values** が 1 つあり、各エントリは `ShapeKeyValueReference` です:

- **Reference** — ブレンドシェイプを設定するオブジェクトへの `AvatarObjectReference`。
- **Shape Key Name** — 参照されたオブジェクトの `SkinnedMeshRenderer` から読み取ったブレンドシェイプ名のドロップダウン。参照がブレンドシェイプを持つレンダラーに解決されない場合は無効になり、シェイプがない場合は赤い **Empty** を表示し、メッシュにそのシェイプがもう含まれていない場合は保存された名前を赤で表示します。
- **Value** — レンダリング前にレンダラーの複製に適用するブレンドシェイプの重み。正の値のみが適用されます。

エントリは、参照されたオブジェクトが所有するジェネレーターの **Object References** 一覧にも記載されている場合にのみ使われます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Icon Generator](./Icon-Generator.md)
