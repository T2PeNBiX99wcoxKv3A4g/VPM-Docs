# リアクティブオブジェクト

**Modular Avatar EX** メニューは、ビルド時または編集時に GameObject のアクティブ状態を変更するリアクティブコンポーネントとビルド状態コンポーネントを追加します。アバターパラメーターによって駆動される条件、ビルド時にオブジェクトをオンまたはオフにする機能、エディター専用のヘルパーオブジェクトをビルドに含めない機能、編集中にコンストレイントを一時的に無効にする機能をカバーします。

これらのコンポーネントはすべて **Add Component &gt; Modular Avatar EX &gt; ...** から追加され、ビルドの終了時にアバターから削除されます。

## Param-Only Object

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

## Local Only Object

**MAEX Local Only Object** は、ローカルプレイヤーがアバターを見ている間オブジェクトを表示するプリセットの param-only コンポーネントです。**Invert Condition** トグルのみを持ちます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object** から追加します。

![MAEX Local Only Object インスペクター](/modular-avatar-extensions/local-only-object.png)

パラメーター `IsLocal` を生成します:

| Invert Condition | 生成される条件 | 動作 |
|------------------|---------------------|----------|
| Off | `IsLocal = 1` (true) | 既定値 0 で非表示、`IsLocal` が 1（ローカルプレイヤー）のときに表示。 |
| On | `IsLocal = 0` (false) | `IsLocal` が 0 のときに表示、`IsLocal` が 1 のときに非表示。 |

設定可能なコンポーネントとは異なり、トグルは生成される Target Value に変換されます。**Param-Only Object** と同じ `ParamOnlyObjectPass` とプレビューを使用します。オブジェクトはビルドでアクティブ化され、条件は **Modular Avatar EX: Param Only** FX レイヤーに書き込まれ、コンポーネントは VRChat アバター専用です。

## Friends-Only Object

**MAEX Friends-Only Object** は、ビューアーのフレンドリスト状態によって制御されるプリセットの param-only コンポーネントです。**Invert Condition** トグルのみを持ちます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object** から追加します。

![MAEX Friends-Only Object インスペクター](/modular-avatar-extensions/friends-only-object.png)

パラメーター `IsOnFriendsList` を生成します:

| Invert Condition | 生成される条件 | 動作 |
|------------------|---------------------|----------|
| Off | `IsOnFriendsList = 1` (true) | 既定値 0 で非表示、`IsOnFriendsList` が 1 のときに表示。 |
| On | `IsOnFriendsList = 0` (false) | `IsOnFriendsList` が 0 のときに表示、`IsOnFriendsList` が 1 のときに非表示。 |

**Param-Only Object** のビルドパス、生成される FX レイヤー、プレビューの動作、VRChat アバターの要件を共有します。

## Preview Mode-Only Object

**MAEX Preview Mode-Only Object** は、`PreviewMode` パラメーターによって制御されるプリセットの param-only コンポーネントです。**Invert Condition** トグルのみを持ちます。

**Add Component &gt; Modular Avatar EX &gt; MAEX Preview Mode-Only Object** から追加します。

![MAEX Preview Mode-Only Object インスペクター](/modular-avatar-extensions/preview-mode-only-object.png)

パラメーター `PreviewMode` を生成します:

| Invert Condition | 生成される条件 | 動作 |
|------------------|---------------------|----------|
| Off | `PreviewMode = 1` (true) | 既定値 0 で非表示、`PreviewMode` が 1 のときに表示。 |
| On | `PreviewMode = 0` (false) | `PreviewMode` が 0 のときに表示、`PreviewMode` が 1 のときに非表示。 |

**Param-Only Object** のビルドパス、生成される FX レイヤー、プレビューの動作、VRChat アバターの要件を共有します。

## Turn On In Build

**MAEX Turn On In Build** は、アバターのビルド中にその GameObject をアクティブ化します。

**Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build** から追加します。

![MAEX Turn On In Build インスペクター](/modular-avatar-extensions/turn-on-in-build.png)

**Settings** の下:

| フィールド | 既定値 | 説明 |
|-------|---------|-------------|
| **Is Early** | オフ | Modular Avatar が実行される前の Generating フェーズで変更を適用します。 |
| **Preview** | オン | エディターでも変更を適用します。 |

情報ボックスは *「このオブジェクトはアバタービルド処理で有効になります。」* と表示します。

**エディターでの動作**

**Turn On or Off** NDMF プレビューは、レンダラーからアバタールートまで上にたどって各レンダラーの表示状態を計算します。各オブジェクトで設定されたアクティブ状態から始め、**Preview** がオンの **Turn Off In Build** を適用してから、**Preview** がオンの **Turn On In Build** を適用します。したがって、同じオブジェクトではオンがオフに勝ちます。無効な祖先はその下のすべてを隠したままです。影響を受けるのは `MeshRenderer` と `SkinnedMeshRenderer` のプロキシのみで、シーンオブジェクトは変更されず、**Preview** がオフのコンポーネントは無視されます。

**ビルド時の動作**

両方の turn-in-build コンポーネントは、GameObject のアクティブ状態を設定する 2 つのパスで処理されます:

- **Is Early** がオン: Modular Avatar がアバターのアクティブ状態を読み取る前の **Generating** フェーズの `TurnInBuildEarlyPass`。
- **Is Early** がオフ: Modular Avatar が実行された後の **Transforming** フェーズの `TurnInBuildDelayPass`。

各パスは非アクティブなオブジェクトも含め、アバタールートの下のコンポーネントを検索します。パス内では **Turn Off** コンポーネントが先に、**Turn On** コンポーネントが 2 番目に適用されるため、両方を持つオブジェクトはアクティブになります。GameObject は現在の状態が異なる場合にのみ変更されます。パスは VRChat アバターだけでなく、すべてのプラットフォームで実行されます。

## Turn Off In Build

**MAEX Turn Off In Build** は、アバターのビルド中にその GameObject を非アクティブ化します。**Turn On In Build** の逆です。

**Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build** から追加します。

![MAEX Turn Off In Build インスペクター](/modular-avatar-extensions/turn-off-in-build.png)

**Settings** の下には同じフィールドがあります: **Is Early**（既定はオフ）と **Preview**（既定はオン）。情報ボックスは *「このオブジェクトはアバタービルド処理で無効になります。」* と表示します。

**エディターでの動作**

**Turn On or Off** プレビューは、オブジェクトまたは祖先が **Preview** オンの状態でオフにされているとき、レンダラーを非表示にします。**Turn On In Build** と同様に、同じオブジェクトの **Turn On In Build** がこのコンポーネントに勝ち、子をオンにしても非アクティブな親は上書きされません。

**ビルド時の動作**

**Turn On In Build** と同じ 2 つのパスを使用します。**Is Early** がオンなら **Generating** フェーズで Modular Avatar の前にオブジェクトが非アクティブ化され、オフなら **Transforming** フェーズで Modular Avatar の後に非アクティブ化されます。どちらの場合も非アクティブなオブジェクトも検索に含まれます。

## Editor Only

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

## Constraint Disabler

**MAEX Constraint Disabler** は、編集中はコンストレイントをオフにし、ビルド中に再びオンにします。これにより、コンストレイントはエディターでオブジェクトを動かしませんが、ビルドされたアバターでは引き続き機能します。

**Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler** から追加します。メニュー項目 **GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** は、選択した GameObject とその子に見つかったすべてのコンストレイントに 1 つずつ追加し、すでに持っているオブジェクトはスキップします。コンストレイントがない、またはすべてにすでに追加済みの場合はダイアログを表示します。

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
- [コンストレイント](./Constraints.md)
