# Constraint Disabler（非推奨）

**MAEX Constraint Disabler** は、編集中はコンストレイントを無効にし、ビルド時に再度有効にするコンポーネントです。これにより、コンストレイントはエディターでオブジェクトを動かさず、ビルドされたアバターでは引き続き動作します。

このコンポーネントは非推奨です。MAEX のコンストレイントラッパーがエディタープレビューを自分で処理するようになったためです。既存のコンポーネントはビルド時に引き続き動作し、Add Component メニューには表示されません。**Convert To MAEX Constraint**（または **GameObject &gt; Modular Avatar EX &gt; Convert Constraints To MAEX**）でコンストレイントを変換すると、対応する Constraint Disabler は自動的に削除されます。インスペクターには置き換えボタンのない非推奨の通知が表示されます。

![MAEX Constraint Disabler インスペクター](/modular-avatar-extensions/constraint-disabler.png)

**Settings** の下:

| フィールド | 既定値 | 説明 |
|-------|---------|-------------|
| **Constraint** | 自動入力 | 無効にするコンストレイントコンポーネント。空の場合、コンポーネントが検証されるときに同じ GameObject 上の最初のコンストレイントが選択されます。 |
| **Is Active** | オン | オフのとき、無効化コンポーネントは何もせず、コンストレイントをエディターとビルドで設定されたままにします。 |

情報ボックスは *「コンストレイントはビルド前に無効にされ、ビルド中に再び有効になります。」* と表示します。

**エディターでの動作**

**Is Active** がオンの状態でコンポーネントが検証または編集されると（プレイモード外）、対象のコンストレイントが無効になります: VRChat コンストレイントは `IsActive` が false に、このパッケージのコンストレイントラッパーは `isActive` が false に、Unity コンストレイントは `constraintActive` プロパティが false に設定されます。これにより、アバターが組み立てられている間にコンストレイントが解決してトランスフォームに書き込むのを止めます。フィールドは **Constraint** コンポーネントを受け付け、割り当てられたコンポーネントがサポートされていない場合は検証エラー **The target component is not a constraint component** を表示します。有効なコンストレイントが同じ GameObject 上にあり、そこに唯一ある場合はフィールドが非表示になります。

**ビルド時の動作**

`ConstraintDisablerPass` は **Generating** フェーズで、コンストレイントラッパーが変換される前、VRChat アバターでのみ実行されます。

- **Is Active** がオフの無効化コンポーネントはスキップされます。
- ターゲットが欠落している場合はエラー **Constraint Not Found**（*The constraint component could not be found.*）を報告します。
- VRChat コンストレイントは `IsActive = true`、パッケージのコンストレイントラッパーは `isActive = true`、Unity コンストレイントは `constraintActive = true` をそれぞれのアクティブプロパティを通じて有効にします。
- その他のコンポーネント型は **Unknown Constraint Type**（*The target component is not a constraint component.*）を報告します。

パスは変換パスの前に実行されるため、ここで復元されたラッパーはビルドされたアバターでアクティブなコンストレイントになります。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
