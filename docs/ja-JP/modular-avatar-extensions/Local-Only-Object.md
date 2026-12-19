# Local Only Object

**MAEX Local Only Object** は、ローカルプレイヤーがアバターを見ている間オブジェクトを表示するプリセットの param-only コンポーネントです。**Invert Condition** トグルのみを持ちます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** から追加します。

![MAEX Local Only Object インスペクター](/modular-avatar-extensions/local-only-object.png)

パラメーター `IsLocal` を生成します:

| Invert Condition | 生成される条件 | 動作 |
|------------------|---------------------|----------|
| Off | `IsLocal = 1` (true) | 既定値 0 で非表示、`IsLocal` が 1（ローカルプレイヤー）のときに表示。 |
| On | `IsLocal = 0` (false) | `IsLocal` が 0 のときに表示、`IsLocal` が 1 のときに非表示。 |

設定可能なコンポーネントとは異なり、トグルは生成される Target Value に変換されます。**Param-Only Object** と同じ `ParamOnlyObjectPass` とプレビューを使用します。オブジェクトはビルドでアクティブ化され、条件は **Modular Avatar EX: Param Only** FX レイヤーに書き込まれ、コンポーネントは VRChat アバター専用です。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
