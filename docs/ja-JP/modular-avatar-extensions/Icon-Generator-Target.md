# MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

これは、別のジェネレーターが生成したアイコンを、自身の GameObject 上の Menu Item に割り当てるエディタ専用のヘルパーです。何もレンダリングせず、独自の設定カードも持ちません。

| フィールド | 説明 |
| --- | --- |
| **アイコンジェネレーター** | ソースジェネレーター。`MAEX Icon Generator` または `MAEX Icon Generator Of Reference` を受け付けます。 |

このコンポーネントは同じ GameObject 上の **Modular Avatar Menu Item** を必要とし、ない場合はインスペクターに **「MA Menu Item」コンポーネントが見つかりません。** が表示されます。オブジェクトがシーン内でアクティブな間、エディタはソースジェネレーターの現在の **アイコン** テクスチャとこのオブジェクトの Menu Item の **PortableControl.Icon** が異なるたびにコピーします。これにより、ジェネレーターを複製せずに 1 つの生成アイコンを複数のメニューエントリで共有できます。コピーされた割り当ては Menu Item に保存されます。

![MAEX Icon Generator Target インスペクター](/modular-avatar-extensions/icon-generator-target.png)

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [MAEX Icon Generator](./Icon-Generator.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md)
