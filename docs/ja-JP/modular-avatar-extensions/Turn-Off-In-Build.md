# Turn Off In Build

**MAEX Turn Off In Build** は、アバターのビルド中にその GameObject を非アクティブ化します。**Turn On In Build** の逆です。

**Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** から追加します。

![MAEX Turn Off In Build インスペクター](/modular-avatar-extensions/turn-off-in-build.png)

**Settings** の下には同じフィールドがあります: **Is Early**（既定はオフ）と **Preview**（既定はオン）。情報ボックスは *「このオブジェクトはアバタービルド処理で無効になります。」* と表示します。

**エディターでの動作**

**Turn On or Off** プレビューは、オブジェクトまたは祖先が **Preview** オンの状態でオフにされているとき、レンダラーを非表示にします。**Turn On In Build** と同様に、同じオブジェクトの **Turn On In Build** がこのコンポーネントに勝ち、子をオンにしても非アクティブな親は上書きされません。

**ビルド時の動作**

**Turn On In Build** と同じ 2 つのパスを使用します。**Is Early** がオンなら **Generating** フェーズで Modular Avatar の前にオブジェクトが非アクティブ化され、オフなら **Transforming** フェーズで Modular Avatar の後に非アクティブ化されます。どちらの場合も非アクティブなオブジェクトも検索に含まれます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
