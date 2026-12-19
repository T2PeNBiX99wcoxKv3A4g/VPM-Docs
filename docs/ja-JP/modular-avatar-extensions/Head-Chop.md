# MAEX Head Chop

![MAEX Head Chop インスペクター](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** は、VRChat の `VRCHeadChop` の代わりとなるラッパーを追加します。VRChat コンポーネントと同じ設定を持ちますが、すべての対象ボーンが直接の `Transform` 参照ではなく Modular Avatar の `AvatarObjectReference` として保存される点が異なります。これにより、アバターの編集や統合中もターゲットは指定したオブジェクトに追従し、アバターのビルド時に実際の `Transform` に解決されます。

このコンポーネントは VRChat SDK ベースパッケージがインストールされている場合（`MAEX_VRCSDK3_BASE`）に利用できます。

## インスペクター

- **対象ボーン**: 追加と削除ボタン、複数行選択を備えた並べ替え可能な一覧。各エントリはスケールする 1 つのボーンを表します:
  - **トランスフォーム**: スケールするボーンを指す `AvatarObjectReference`。参照はアバターのビルド時にラッパーからの相対で解決されます。
  - **スケールファクター**: 0 から 1 のスライダーと数値フィールド。`0` はボーンが完全にスケールで消されることを意味し、`1` は通常のスケールを保ちます。
  - **適用条件**: エントリをスケールするタイミングを選ぶポップアップ。選択肢は **常に適用**、**VR のみ**、**VR 以外のみ**（`VRCHeadChop.HeadChopBone.ApplyCondition` の値）です。
- **全体スケールファクター**: 0 から 1 のスライダーと数値フィールド。すべての対象ボーンに適用されます: `0` は対象のすべてのボーンをスケールで消し、`1` は各ボーン自身のファクターに任せます。既定値は `1` です。

インスペクターには情報ボックスも表示されます:

> ビルド時に VRC Head Chop コンポーネントに変換されます。トランスフォームは参照なので対象オブジェクトに追従し、このコンポーネントへのアニメーションも変換先のコンポーネントへ移動します。

エディタでのスケールのプレビューはありません。効果はビルドされたアバター内の変換後の `VRCHeadChop` によって適用されます。

## ビルド時の変換

`HeadChopConvertPass` はアバター内のすべてのラッパーを `VRCHeadChop` に変換します:

- パスは VRChat Avatar 3.0 プラットフォーム上で、Modular Avatar プラグインの後に、NDMF の **Transforming** フェーズで実行されます。Modular Avatar の後に実行されるため、Modular Avatar が移動または統合したオブジェクトへの参照は、ビルドに最終的に含まれるオブジェクトに解決できます。
- アバター階層内のすべての `ModularAvatarExtensionsHeadChop` コンポーネントを、非アクティブなオブジェクトも含めて見つけます。
- 各ラッパーについて、同じ GameObject に `VRCHeadChop` を追加し、次をコピーします:
  - **対象ボーン** を同じ一覧位置に同じ順序で。各エントリの参照はラッパーを通じて `Transform` に解決され、その **スケールファクター** と **適用条件** がコピーされます。見つからないエントリはスケールファクター `0` と **常に適用** を使用します。
  - **全体スケールファクター** とコンポーネントの有効状態。
- その後、ラッパーコンポーネントは破棄されるので、ビルドされたアバターには `VRCHeadChop` だけが残ります。
- 参照を解決できないエントリは同じインデックスの空のエントリとして残るため、インデックスで対象ボーンを指定するアニメーションカーブはアニメーションしていたボーンを指したままになります。ターゲットが 1 つでも欠けている場合、ビルドは情報メッセージ **A head chop target is missing** を詳細「`<object name>`: N target(s) have no object, so they were left empty.」とともに報告します。
- 変換中の例外はラッパーをコンテキストオブジェクトとして報告され、再スローされます。

## アニメーションのリターゲティング

ラッパーはビルド時に破棄されるため、`ModularAvatarExtensionsHeadChop` にバインドされたアニメーションカーブは、存在しなくなったコンポーネントを操作することになります。パスはビルドのアニメーターサービスを通じて各ラッパーの GameObject のすべてのアニメーションパス（オブジェクトが移動元のパスも含む）を収集し、それらのパスで使われている各クリップをリターゲットします:

| `ModularAvatarExtensionsHeadChop` のカーブ | `VRCHeadChop` での変換先 |
| --- | --- |
| `m_Enabled` | `m_Enabled` |
| `globalScaleFactor` | `globalScaleFactor` |
| `targetBones.Array.size` | `targetBones.Array.size` |
| `targetBones.Array.data[i].scaleFactor` | `targetBones.Array.data[i].scaleFactor` |
| `targetBones.Array.data[i].applyCondition` | `targetBones.Array.data[i].applyCondition` |
| `targetBones.Array.data[i].transform` または `targetBones.Array.data[i].transform.targetObject` のオブジェクト参照カーブ | `targetBones.Array.data[i].transform` のオブジェクト参照カーブ。キーフレームの値は `GameObject`、`Transform`、または `Component` から `Transform` に変換 |

変換された各カーブについて、カーブは同じオブジェクトパスで `VRCHeadChop` のバインディングに書き込まれ、元のラッパーのバインディングはクリアされます。null のオブジェクト参照キーフレームは null のままです。対応するプロパティがないカーブは変更されずに残ります。リターゲティングにはビルドのアニメーターサービスが必要です。それらを提供しないビルドでは、ラッパーは変換されますがカーブはリターゲットされません。

## 既存の VRC Head Chop の変換

既存の `VRCHeadChop` コンポーネントを逆方向に、参照ベースのラッパーに変換することもできます:

- `VRCHeadChop` コンポーネントのヘッダーのコンテキストメニューにある **Convert To MAEX Head Chop** は、その 1 つのコンポーネントを変換します。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** は、選択したオブジェクトの下にあるすべての有効な `VRCHeadChop` を変換します。コンポーネントを非同期で処理し、エディタの応答性を保つために処理の間で制御を譲り、作業を 1 つの Undo グループにまとめます。成功するとコンソールに `[Modular Avatar EX] Converted N head chops to MAEX head chops.` をログ出力します。スキップされたものがある場合、ダイアログに件数と最初の 10 件の問題が表示され、各問題はコンソール警告としてログ出力されます。有効なコンポーネントが見つからない場合は、選択範囲の下に変換する VRC Head Chop コンポーネントがないことを伝えるダイアログが表示されます。

変換は同じ GameObject に `ModularAvatarExtensionsHeadChop` を追加し、各トランスフォームをそのオブジェクトへの `AvatarObjectReference` に置き換え、スケールファクター、適用条件、**全体スケールファクター**、有効状態をコピーしてから、古い `VRCHeadChop` を破棄します。変換は 1 つの折りたたまれたグループ内で `Undo` に記録されるため、1 回の Undo で前のコンポーネントに戻ります。

`VRCHeadChop` は次のすべてを満たす場合にのみ変換されます:

- アバターの下にあること（そうでない場合のメッセージは `'<name>' is not under an avatar.`）。
- その GameObject にまだ `ModularAvatarExtensionsHeadChop` がないこと（そうでない場合は `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- null でないすべてのターゲットトランスフォームがアバターのルートまたはその子であること。アバター外のターゲットは `'<name>': The target transform <transform name> is outside the avatar.` で変換を中止します。空のターゲットエントリは同じインデックスのまま空で残ります。

コンポーネントを渡さない場合は「There is nothing to convert.」を報告します。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
