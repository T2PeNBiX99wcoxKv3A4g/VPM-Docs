# MAEX Phys Bone Root Transform Path（非推奨）

![MAEX Phys Bone Root Transform Path インスペクター](/modular-avatar-extensions/phys-bone-root-transform-path.png)

`VRCPhysBone` を対象にします。**ルート・トランスフォーム** に加えて、上で説明した **無視する Transform** と **コライダー** のオブジェクト参照一覧があり、それぞれ独自の切り替えで制御され、参照された Phys Bone の `ignoreTransforms` と `colliders` に適用されます。

## 非推奨と移行

4 つの **Root Transform Path** コンポーネントは非推奨です。MAEX ダイナミクスラッパーがすべてのトランスフォームを自身で `AvatarObjectReference` として保持するようになったためです。既存のコンポーネントはビルド時に引き続き動作しますが、Add Component メニューには表示されず、対応する MAEX ラッパーへの置き換えボタンをインスペクターに表示します。

| 非推奨コンポーネント | 置き換え先 | 参照する VRChat コンポーネント |
| --- | --- | --- |
| `ModularAvatarExtensionsPhysBoneRootTransformPath` | **MAEX Phys Bone** | `VRCPhysBone` |
| `ModularAvatarExtensionsPhysBoneColliderRootTransformPath` | **MAEX Phys Bone Collider** | `VRCPhysBoneCollider` |
| `ModularAvatarExtensionsContactSenderRootTransformPath` | **MAEX Contact Sender** | `VRCContactSender` |
| `ModularAvatarExtensionsContactReceiverRootTransformPath` | **MAEX Contact Receiver** | `VRCContactReceiver` |

インスペクターは従来の **参照** セクションの上に **非推奨のコンポーネント** の通知と **MAEX ... に置き換える** ボタンを表示します。ボタンをクリックすると、選択した各コンポーネントが 1 つの Undo グループで置き換えられます:

- オブジェクトに対応する VRChat コンポーネント（`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender`、`VRCContactReceiver`）がある場合、その設定とトランスフォーム参照は新しい MAEX ラッパーに移され、VRChat コンポーネントは削除されます。
- オブジェクトに対応する VRChat コンポーネントがない場合、既定値の新しい MAEX ラッパーが同じ GameObject に作成されます。
- パスコンポーネントの **ルート・トランスフォーム** 参照はラッパーの **ルート・トランスフォーム** になります。Phys Bone では、**無視する Transform** または **コライダー** が有効な場合、その参照一覧がラッパーの `ignoreTransforms` または `colliders` 一覧を置き換えます。
- 非推奨コンポーネントは削除されます。

置き換えボタンは、対象オブジェクトにすでに対応する MAEX ラッパーがある場合、VRChat コンポーネントがアバターの下にない場合、または参照がアバター外にあるため VRChat コンポーネントを変換できない場合に無効になります。

## 従来の参照とビルド時の動作

4 つすべてが **参照** セクションを表示し、コンポーネントフィールド（**フィズボーン**、**フィズボーン・コライダー**、**コンタクト・センダー**、または **コンタクト・レシーバー** とラベル付けされています）と **ルート・トランスフォーム**（オブジェクト参照）があります。コンポーネントフィールドは必須で、何も割り当てられていないときは「必要なコンポーネントが見つかりません。」と表示します。参照されたコンポーネントが同じ GameObject 上にあり、そこに適したコンポーネントが 1 つしかない場合、コンポーネント行は自動的に非表示になります。ラッパーのコンポーネントフィールドが空のときは、同じ GameObject から自身で補完します。

シーンオブジェクトを編集している間、コンポーネントまたは参照を変更すると、参照先の VRChat コンポーネントの `rootTransform` がすぐに更新されます（Undo 可能な変更として）。参照をクリアすると、ターゲットの `rootTransform` がクリアされます。Phys Bone のバリアントにはさらに **無視する Transform** と **コライダー** の一覧があり、それぞれの一覧ヘッダーに切り替えがあります。切り替えがオンのとき、一覧は `VRCPhysBone` の `ignoreTransforms` または `colliders` を解決された参照で置き換えます。切り替えがオンで一覧が空のときは、対応する既存のエントリがクリアされます。

ビルド時、**Root Transform Path** パスはダイナミクス変換パスの後、**Generating** 中に実行されます。アバターの下にある各パスラッパーについて、割り当てられたコンポーネント（または同じ GameObject 上の対象型のコンポーネント）を見つけ、Avatar Pose System の構成の場合は `APS_PB` という名前の子にフォールバックします。アバタールートの下でラッパーのパス参照を解決し、見つかったトランスフォームが異なる場合はコンポーネントの `rootTransform` に書き込みます。次の場合にエラーが報告されます:

- ターゲットコンポーネントが見つからない — **ルートトランスフォームが見つかりません**（「{0} コンポーネントが見つかりません。」。コンポーネントのパスを確認してください）;
- ラッパーに無効な参照パスがある — **無効な参照パス**（ラッパーはビルドでスキップされます。ルートトランスフォームのパスを確認してください）;
- パスがアバタールートの下でオブジェクトを見つけられない — **参照パスが見つかりません**（「パス『{0}』に一致するものが見つかりません。」。ルートトランスフォームのパスを確認してください）。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [MAEX Phys Bone](./Phys-Bone.md)
