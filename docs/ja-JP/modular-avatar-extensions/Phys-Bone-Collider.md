# MAEX Phys Bone Collider

![MAEX Phys Bone Collider インスペクター](/modular-avatar-extensions/phys-bone-collider.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider** から追加します。このコンポーネントは `VRCPhysBoneCollider` にビルドされます。

**ルートトランスフォーム** はインスペクターの上部にあるオブジェクト参照です。残りは 3 つのセクションに分かれています:

## グローバルコリジョン

**グローバルコリジョン** は `AdvancedBool` の値 **無効**、**有効**、**その他** を使います（既定は **無効**）。**コンテンツ種別** はグローバルコリジョンが **その他** のときに表示され、**自分を許可** / **他人を許可** は **その他** でコンテンツ種別に **アバター** が含まれるときに表示されます。グローバルコリジョンを **無効** から変更するとコンテンツ種別が **すべて** に設定され、**無効** に戻すと **なし** に設定されます。2 つの許可切り替えの既定はオンです。

## 形状

| フィールド | 制御する内容 |
| --- | --- |
| **形状** | **Sphere**（既定）、**Capsule**、または **Plane**。 |
| **半径** | 球またはカプセルの半径（既定 `0.5`）。 |
| **高さ** | カプセルの高さ（既定 `2`）。 |
| **位置** | 形状のローカル位置オフセット（既定 `0`）。 |
| **回転** | オイラー角として編集するローカル回転オフセット（既定は単位回転）。 |
| **内側に限定** | 衝突するボーンを形状の外側ではなく内側に保ちます。 |
| **ボーンを球として扱う** | 衝突するボーンをカプセルではなく球として扱います。 |

## ギズモ

**ギズモの色** の既定は緑で、VRChat コライダーの色です。コライダー形状は解決されたルートトランスフォーム、回転オフセット、最大の軸スケールを使ってシーンビューに描画されます。

## VRCPhysBoneCollider への変換

ビルド時、パスは `VRCPhysBoneCollider` を追加し、一致するフィールドをコピーし、**ルートトランスフォーム** を解決して（ラッパーのトランスフォームにフォールバックします）、ラッパーを削除します。GameObject にすでに `VRCPhysBoneCollider` がある場合、ラッパーは致命的ではないメッセージとともにスキップされ、削除されます。

## 既存の VRChat ダイナミクスの変換

ビルドを待たずに、既存の VRChat ダイナミクスコンポーネントをラッパーに変換できます。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender`、`VRCContactReceiver` のコンポーネントコンテキストメニューには **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender**、**Convert To MAEX Contact Receiver** があります。**GameObject &gt; Modular Avatar EX** の下の一括項目は選択範囲の下にある一致するすべてのコンポーネントを変換します: **Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX**、**Convert Contact Receivers To MAEX**。

変換は VRChat コンポーネントの値を名前でコピーし、トランスフォーム参照をオブジェクト参照に変換し、VRChat コンポーネントをラッパーに置き換えます。GameObject 上に対応する Root Transform Path ラッパーがあれば、ラッパーが直接参照を保持するため削除されます。変換するものがない場合、オブジェクトにすでにラッパーがある場合、またはオブジェクトがアバターの下にない場合は変換が拒否されて報告されます。アバター外のトランスフォーム、無視トランスフォーム、コライダー参照も失われないように変換を拒否します。同じ GameObject にすでに対応する MAEX ラッパーがある場合は、エラーで変換が拒否されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
