# Friends-Only Object

**MAEX Friends-Only Object** は、ビューアーのフレンドリスト状態によって制御されるプリセットの param-only コンポーネントです。**Invert Condition** トグルのみを持ちます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** から追加します。

![MAEX Friends-Only Object インスペクター](/modular-avatar-extensions/friends-only-object.png)

パラメーター `IsOnFriendsList` を生成します:

| Invert Condition | 生成される条件 | 動作 |
|------------------|---------------------|----------|
| Off | `IsOnFriendsList = 1` (true) | 既定値 0 で非表示、`IsOnFriendsList` が 1 のときに表示。 |
| On | `IsOnFriendsList = 0` (false) | `IsOnFriendsList` が 0 のときに表示、`IsOnFriendsList` が 1 のときに非表示。 |

**Param-Only Object** のビルドパス、生成される FX レイヤー、プレビューの動作、VRChat アバターの要件を共有します。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
