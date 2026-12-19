# Param-Only Object

**MAEX Param-Only Object** は、Modular Avatar の Object Toggle や手書きのアニメーションなしで、Animator パラメーターによってオブジェクトの表示を制御します。ビルド中にオブジェクトがアクティブ化され、パラメーター条件が満たされないときにそれを無効にする FX レイヤーが追加されます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Param-Only Object** から追加します。

![MAEX Param-Only Object インスペクター](/modular-avatar-extensions/param-only-object.png)

| フィールド | 説明 |
|-------|-------------|
| **Invert Condition** | コンポーネントに保存されます（`reverse`）。現在のビルドパスとプレビューではこの値は読み取られません。条件の向きは各エントリーの **Target Value** から決まります。条件を反転するには Target Value に 0（または下記のバリエーションのいずれか）を使ってください。 |
| パラメーターリスト | **+** / **-** ボタン付きの並べ替え可能なリスト。空のリストは **List is empty** と表示します。各エントリーはパラメーター名、型（**Float**、**Int**、**Bool**）、および対応するフィールド型（float、整数、トグル）で描画される **Target Value** を保存します。 |

オブジェクト上のすべてのパラメーターは、同じ GameObject 上のすべての param-only コンポーネントにまたがってマージされます。重複するパラメーター名は最初のエントリーが保持されます。オブジェクトは、リストされたすべての条件が満たされた場合にのみ表示されます。

**エディターでの動作**

NDMF プレビューは、すべてのパラメーターを既定値 0 として、オブジェクトの既定の表示状態を描画します。いずれかの条件の **Target Value** が正の場合、`MeshRenderer` または `SkinnedMeshRenderer` のプロキシを非表示にし、オブジェクトとその祖先の設定されたアクティブ状態を尊重します。プレビューは **Param Only Object** プレビュートグルで制御され、シーンオブジェクトのアクティブ状態は変更しません。

**ビルド時の動作**

`ParamOnlyObjectPass` は **Transforming** フェーズで Modular Avatar の前に実行され、VRChat アバターでのみ動作します。

- 生成されたアニメーションが非表示にできるよう、対象オブジェクトはすべてアクティブ化されます。
- パスはオブジェクト上のすべてのパラメーターを収集し、エントリーがないオブジェクトは非致命的な **No Parameters** エラーを報告してスキップします。GameObject が欠落している場合は **Game Object Is Missing** を報告します。
- FX レイヤー **Modular Avatar EX: Param Only**（Override、weight 1）を追加し、デフォルトステートにダイレクトブレンドツリーを持たせます。各条件は、共有の空クリップと `m_IsActive` に 0 をキーするクリップの間で、そのパラメーターに対する 1D ブレンドツリーです。すべての子は Modular Avatar の内部パラメーター `__ModularAvatarInternal/One` で重み付けされます。
- 正の Target Value は、パラメーター値 0 でオブジェクトを非表示にし、パラメーターが Target Value に達すると表示します。Target Value が 0 の場合は、パラメーターが 1 に達すると非表示にします。
- FX コントローラーにないパラメーターは、既定値 0 の **Float** として宣言されます。保存された **Float/Int/Bool** 型は、**Target Value** のインスペクターエディターを選ぶだけです。
- アバターに FX コントローラーがない場合、オブジェクトはアクティブ化されますがレイヤーは生成されないため、表示されたままになります。

VRChat アバターが必要です。パスは VRChat Avatar 3.0 プラットフォーム向けに登録されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
