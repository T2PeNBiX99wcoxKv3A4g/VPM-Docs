# MAEX Contact Sender

![MAEX Contact Sender インスペクター](/modular-avatar-extensions/contact-sender.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender** から追加します。このコンポーネントは `VRCContactSender` にビルドされます。インスペクターには **形状**、**フィルタリング**、**ギズモ** のセクションがあり、形状とフィルタリングには VRChat の Contact のドキュメントを開く **?** ヘルプボタンがあります。

## 形状

| フィールド | 表示と意味 |
| --- | --- |
| **形状** | **Sphere**（既定）、**Capsule**、または **Box**。 |
| **半径** | 形状が **Box** でない場合に表示。既定 `0.5`。 |
| **高さ** | **Capsule** の場合のみ表示。既定 `2`。 |
| **サイズ** | **Box** の場合のみ表示。既定 `(1, 1, 1)`。 |
| **位置** | ローカル位置オフセット（既定 `0`）。 |
| **回転** | オイラー角として編集するローカル回転オフセット（既定は単位回転）。 |

## フィルタリング

- **コンテンツ種別**: コンタクトが相互作用する対象（既定 `Everything`）。
- **ローカルのみ**: コンタクトがローカル専用かどうか（既定はオフ）。
- **コリジョンタグ**: 並べ替え可能な文字列リスト。各行に VRChat の推奨タグを一覧表示するタグピッカーがあり、タグ用の自由入力フィールドもあります。どの候補とも一致しないタグは **カスタム** と表示されます。既定の一覧は空です。

Contact Sender には **自分を許可** や **他人を許可** フィールドはありません。それらはレシーバーの権限です。

## ギズモ

**ギズモを表示** はシーンビューの描画を切り替えます（既定でオン）。**ギズモの色** の既定は黄色で、VRChat 送信側の色です。形状はルートトランスフォームの空間に描画されます。

## VRCContactSender への変換

ビルド時、パスは `VRCContactSender` を追加し、一致するフィールドをコピーし、**ルートトランスフォーム** を解決して（ラッパーのトランスフォームにフォールバックします）、ラッパーを削除します。GameObject にすでに何らかのコンタクトコンポーネント（`ContactBase`）がある場合、ラッパーは致命的ではないメッセージとともにスキップされ、削除されます。

## 既存の VRChat ダイナミクスの変換

ビルドを待たずに、既存の VRChat ダイナミクスコンポーネントをラッパーに変換できます。`VRCPhysBone`、`VRCPhysBoneCollider`、`VRCContactSender`、`VRCContactReceiver` のコンポーネントコンテキストメニューには **Convert To MAEX Phys Bone**、**Convert To MAEX Phys Bone Collider**、**Convert To MAEX Contact Sender**、**Convert To MAEX Contact Receiver** があります。**GameObject &gt; Modular Avatar EX** の下の一括項目は選択範囲の下にある一致するすべてのコンポーネントを変換します: **Convert Phys Bones To MAEX**、**Convert Phys Bone Colliders To MAEX**、**Convert Contact Senders To MAEX**、**Convert Contact Receivers To MAEX**。

変換は VRChat コンポーネントの値を名前でコピーし、トランスフォーム参照をオブジェクト参照に変換し、VRChat コンポーネントをラッパーに置き換えます。GameObject 上に対応する Root Transform Path ラッパーがあれば、ラッパーが直接参照を保持するため削除されます。変換するものがない場合、オブジェクトにすでにラッパーがある場合、またはオブジェクトがアバターの下にない場合は変換が拒否されて報告されます。アバター外のトランスフォーム、無視トランスフォーム、コライダー参照も失われないように変換を拒否します。同じ GameObject にすでに対応する MAEX ラッパーがある場合は、エラーで変換が拒否されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
