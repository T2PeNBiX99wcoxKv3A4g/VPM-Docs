# アバターとレンダリング

Modular Avatar Extensions には、**Add Component** の **Modular Avatar EX** メニューにアバターとレンダリング用のヘルパーがあります。これらはビルド時のヘルパーです: アバターのオブジェクトにコンポーネントを追加してインスペクターで設定すると、Modular Avatar の NDMF パイプラインを通じてアバターがビルドされるときに効果が適用されます。

| コンポーネント | メニュー項目 | 利用条件 |
| --- | --- | --- |
| Head Chop | **Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** | VRChat SDK ベース（`com.vrchat.base`） |
| Change Material In Build | **Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** | 常に利用可能 |
| GPU Instancing | **Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** | ビルドパスには VRChat Avatars SDK（`com.vrchat.avatars`） |
| d4rk Avatar Optimizer Exclude | **Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** | d4rk Avatar Optimizer（`d4rkpl4y3r.d4rkavataroptimizer`）がインストールされていること |

4 つのコンポーネントはすべて `AvatarMaexComponent` から派生し、`INDMFEditorOnly` でマークされています。また、各コンポーネントは `[DisallowMultipleComponent]` でマークされています。パッケージの最終ビルド手順は、コンポーネントが `DontDestroyOnBuild` でオプトアウトしない限り、ビルドされたアバターからこれらのコンポーネントを削除します（この 4 つの中では d4rk Avatar Optimizer Exclude のみがオプトアウトします）。インスペクターはパッケージの UI Toolkit レイアウトを使用し、パッケージの言語ピッカーで選択された言語に従います。

## MAEX Head Chop

![MAEX Head Chop インスペクター](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** は、VRChat の `VRCHeadChop` の代わりとなるラッパーを追加します。VRChat コンポーネントと同じ設定を持ちますが、すべての対象ボーンが直接の `Transform` 参照ではなく Modular Avatar の `AvatarObjectReference` として保存される点が異なります。これにより、アバターの編集や統合中もターゲットは指定したオブジェクトに追従し、アバターのビルド時に実際の `Transform` に解決されます。

このコンポーネントは VRChat SDK ベースパッケージがインストールされている場合（`MAEX_VRCSDK3_BASE`）に利用できます。

### インスペクター

- **対象ボーン**: 追加と削除ボタン、複数行選択を備えた並べ替え可能な一覧。各エントリはスケールする 1 つのボーンを表します:
  - **トランスフォーム**: スケールするボーンを指す `AvatarObjectReference`。参照はアバターのビルド時にラッパーからの相対で解決されます。
  - **スケールファクター**: 0 から 1 のスライダーと数値フィールド。`0` はボーンが完全にスケールで消されることを意味し、`1` は通常のスケールを保ちます。
  - **適用条件**: エントリをスケールするタイミングを選ぶポップアップ。選択肢は **常に適用**、**VR のみ**、**VR 以外のみ**（`VRCHeadChop.HeadChopBone.ApplyCondition` の値）です。
- **全体スケールファクター**: 0 から 1 のスライダーと数値フィールド。すべての対象ボーンに適用されます: `0` は対象のすべてのボーンをスケールで消し、`1` は各ボーン自身のファクターに任せます。既定値は `1` です。

インスペクターには情報ボックスも表示されます:

> ビルド時に VRC Head Chop コンポーネントに変換されます。トランスフォームは参照なので対象オブジェクトに追従し、このコンポーネントへのアニメーションも変換先のコンポーネントへ移動します。

エディタでのスケールのプレビューはありません。効果はビルドされたアバター内の変換後の `VRCHeadChop` によって適用されます。

### ビルド時の変換

`HeadChopConvertPass` はアバター内のすべてのラッパーを `VRCHeadChop` に変換します:

- パスは VRChat Avatar 3.0 プラットフォーム上で、Modular Avatar プラグインの後に、NDMF の **Transforming** フェーズで実行されます。Modular Avatar の後に実行されるため、Modular Avatar が移動または統合したオブジェクトへの参照は、ビルドに最終的に含まれるオブジェクトに解決できます。
- アバター階層内のすべての `ModularAvatarExtensionsHeadChop` コンポーネントを、非アクティブなオブジェクトも含めて見つけます。
- 各ラッパーについて、同じ GameObject に `VRCHeadChop` を追加し、次をコピーします:
  - **対象ボーン** を同じ一覧位置に同じ順序で。各エントリの参照はラッパーを通じて `Transform` に解決され、その **スケールファクター** と **適用条件** がコピーされます。見つからないエントリはスケールファクター `0` と **常に適用** を使用します。
  - **全体スケールファクター** とコンポーネントの有効状態。
- その後、ラッパーコンポーネントは破棄されるので、ビルドされたアバターには `VRCHeadChop` だけが残ります。
- 参照を解決できないエントリは同じインデックスの空のエントリとして残るため、インデックスで対象ボーンを指定するアニメーションカーブはアニメーションしていたボーンを指したままになります。ターゲットが 1 つでも欠けている場合、ビルドは情報メッセージ **A head chop target is missing** を詳細「`<object name>`: N target(s) have no object, so they were left empty.」とともに報告します。
- 変換中の例外はラッパーをコンテキストオブジェクトとして報告され、再スローされます。

### アニメーションのリターゲティング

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

### 既存の VRC Head Chop の変換

既存の `VRCHeadChop` コンポーネントを逆方向に、参照ベースのラッパーに変換することもできます:

- `VRCHeadChop` コンポーネントのヘッダーのコンテキストメニューにある **Convert To MAEX Head Chop** は、その 1 つのコンポーネントを変換します。
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** は、選択したオブジェクトの下にあるすべての有効な `VRCHeadChop` を変換します。コンポーネントを非同期で処理し、エディタの応答性を保つために処理の間で制御を譲り、作業を 1 つの Undo グループにまとめます。成功するとコンソールに `[Modular Avatar EX] Converted N head chops to MAEX head chops.` をログ出力します。スキップされたものがある場合、ダイアログに件数と最初の 10 件の問題が表示され、各問題はコンソール警告としてログ出力されます。有効なコンポーネントが見つからない場合は、選択範囲の下に変換する VRC Head Chop コンポーネントがないことを伝えるダイアログが表示されます。

変換は同じ GameObject に `ModularAvatarExtensionsHeadChop` を追加し、各トランスフォームをそのオブジェクトへの `AvatarObjectReference` に置き換え、スケールファクター、適用条件、**全体スケールファクター**、有効状態をコピーしてから、古い `VRCHeadChop` を破棄します。変換は 1 つの折りたたまれたグループ内で `Undo` に記録されるため、1 回の Undo で前のコンポーネントに戻ります。

`VRCHeadChop` は次のすべてを満たす場合にのみ変換されます:

- アバターの下にあること（そうでない場合のメッセージは `'<name>' is not under an avatar.`）。
- その GameObject にまだ `ModularAvatarExtensionsHeadChop` がないこと（そうでない場合は `'<name>' already has a ModularAvatarExtensionsHeadChop.`）。
- null でないすべてのターゲットトランスフォームがアバターのルートまたはその子であること。アバター外のターゲットは `'<name>': The target transform <transform name> is outside the avatar.` で変換を中止します。空のターゲットエントリは同じインデックスのまま空で残ります。

コンポーネントを渡さない場合は「There is nothing to convert.」を報告します。

## MAEX Change Material In Build

![MAEX Change Material In Build インスペクター](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** は、アバターのビルド中に `Renderer` のマテリアルを置き換えます。マテリアルを変更したい `Renderer` と同じ GameObject にコンポーネントを配置してください。コンポーネントは自身のオブジェクト上の `Renderer` を探します。

インスペクターは、マテリアル変更（`MaterialChangeData` エントリ）の並べ替え可能な一覧を、下部の追加と削除ボタンとともに表示します。各エントリには 2 つの行があります:

- **スロットピッカー**: 対象 `Renderer` のマテリアルスロットを一覧表示するドロップダウンで、`Element 0: <material name>`（マテリアルのないスロットでは `Element 0: Empty`）として整形されます。閉じたフィールドは選択したスロットを `Element 0` と表示します。スロットを選ぶと、隣のプレビューフィールドにそのスロットに現在入っているマテリアルも入ります。内部データはスロットのインデックス（`MaterialIndex`）を保存します。
- **変更先のマテリアル**: 置き換え用の `Material` アセット用の Object フィールド（シーンオブジェクトは不可）。エントリの `Material` として保存されます。
- それらの間にある読み取り専用の Object フィールドは、選択したスロットに現在割り当てられているマテリアルをプレビューとして表示します。

同じオブジェクトに `Renderer` が見つからない場合、各エントリに警告 **Renderer is not assigned or found in the target component.** が表示されます。コンポーネントはキャッシュされた `Renderer` 参照を保持し、コンポーネントが検証されるときに更新されます。カスタム UI が利用できないプレハブオーバーライドの比較では、各エントリは保存されたスロットインデックスとマテリアルフィールドの単純な表示にフォールバックします。

### ビルドパス

`ChangeMaterialInBuildPass` は MAEX プラグインの **Generating** フェーズ（プラグインはすべてのプラットフォームで実行され、このフェーズは Modular Avatar の **Transforming** フェーズより前です）に変更を適用します:

- アバター階層内のすべての `ModularAvatarExtensionsChangeMaterialInBuild` を、非アクティブなオブジェクトも含めて見つけ、見つけた数をログ出力します。
- 各コンポーネントについて、`GetComponent<Renderer>()` で同じ GameObject 上の `Renderer` を取得します。ない場合は致命的ではないエラーを報告してそのコンポーネントをスキップします:
  - **レンダラーが見つかりません**: 「Change Material In Build コンポーネントのオブジェクトにレンダラーがありません。」ヒントは「レンダラーがあるオブジェクトにコンポーネントを置いてください。」
- レンダラーの `sharedMaterials` を 1 回読み取り、`MaterialChangeData` を `MaterialIndex` のみで比較してエントリをスロットインデックスで重複排除します。一覧に同じスロットのエントリが複数ある場合、そのスロットでは最初のエントリのみが使われます。
- インデックスが `0` 未満、またはマテリアルスロットの数以上のエントリは致命的ではないエラーとして報告されます。最初の無効なエントリのみが報告され、有効なエントリは引き続き適用されます:
  - **マテリアルのインデックスが範囲外です**: 「マテリアルのインデックス {0} は範囲外です（レンダラーのマテリアルは {1} 個）。」`{0}` にはインデックス、`{1}` にはスロット数が入ります。ヒントは「レンダラーにあるスロットを選ぶか、先にマテリアルを追加してください。」
- 有効な各エントリは、そのエントリのインデックスにある共有マテリアル配列に置き換え用マテリアルを書き込みます。置き換え用マテリアルが残っていないエントリは、そのスロットをマテリアルなしにクリアします。更新された配列は `renderer.sharedMaterials` で書き戻されるので、ビルドされたアバターのレンダラーは置き換えを使います。プロジェクトのソースアセットとビルド外のシーンレンダラーは変更されません。

## MAEX GPU Instancing

![MAEX GPU Instancing インスペクター](/modular-avatar-extensions/gpu-instancing.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** は、アバターのビルド時にアバターが使うマテリアルの GPU インスタンシングを有効にします。このコンポーネントに設定はありません。アバター内のどこかにある 1 つのコンポーネントが、非アクティブなオブジェクト上のものであってもアバター全体に適用されます。レンダラー上や特定のオブジェクト上にある必要はありません。

インスペクターには **動作** セクションがあり、情報ボックスが表示されます:

> アバターのビルド時に、使用しているすべてのマテリアルを GPU Instancing を有効にしたコピーに置き換えます。アニメーションで切り替えるマテリアルも対象で、すでに有効なマテリアルはそのまま使われます。

その下にヒントがあります:

> アバター内のどこかに 1 つあれば、アバター全体に適用されます。

### ビルドパス

ビルド処理は `GpuInstancingPass` によって実装され、VRChat Avatars SDK がインストールされている場合（`MAEX_VRCSDK3_AVATARS`）にのみコンパイルされ、VRChat Avatar 3.0 プラットフォームで実行され、ビルドのアニメーターサービス（`AnimatorServicesContext`）を使用します:

- アバターの階層内のどこにも `ModularAvatarExtensionsGpuInstancing` コンポーネントがない場合（非アクティブなオブジェクトも含む）、パスは何も変更せずに戻ります。
- それ以外の場合は、アバターの下にあるすべての `Renderer` を非アクティブなものも含めて巡回し、`renderer.sharedMaterials` の各エントリを調べます。マテリアルはソースマテリアルをキーとするキャッシュを通じて解決されるため、複数のスロット、レンダラー、クリップで使われるマテリアルは 1 つの置き換えにマップされます:
  - `null` のスロットは `null` のままです。
  - すでに `enableInstancing` が `true` に設定されているマテリアルはそのまま使われ、コピーも変更もされません。
  - それ以外のマテリアルは `new Material(material) { enableInstancing = true }` でコピーされます。コピーはビルドのアセットセーバーに登録され、レンダラー上の元のマテリアルを置き換えます。
- マテリアルはそれを使う他のすべてと共有されるプロジェクトアセットであるため、元のマテリアルは変更されず、コピーのみがビルドされたアバターで使われます。
- アニメーションクリップも対象です。パスはビルドのアニメーションインデックスでオブジェクト参照カーブから参照されるすべての `Material` を解決し（クリップにのみ現れてどのレンダラーにもないマテリアルも含む）、それらのカーブを書き換えて、アニメーションのマテリアル切り替えが元のマテリアルではなくコピーを指すようにします。

## MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude インスペクター](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** は、付いているオブジェクトを d4rk Avatar Optimizer が最適化しないようにマークします。コンポーネント、インスペクター、パッチは、プロジェクトに d4rk Avatar Optimizer パッケージ（`d4rkpl4y3r.d4rkavataroptimizer`）がインストールされている場合にのみコンパイルされ、`MAEX_D4RK_AVATAR_OPTIMIZER` が定義されます。コンポーネントに設定はありません。

インスペクターには情報ボックスが 1 つ表示されます:

> このオブジェクトは d4rk Avatar Optimizer から除外されます。

### 除外の仕組み

- パッケージは、Harmony パッチローダー `Loader`（修飾名 `io.github.ykysnk.modular-avatar-extensions.patches`、表示名 **Modular Avatar Extensions Patches**）を通じて Harmony パッチ `D4RkAvatarOptimizerPatches` を登録します。パッチは `MAEX_D4RK_AVATAR_OPTIMIZER` が定義されている場合にのみ読み込まれます。
- パッチは `d4rkAvatarOptimizer.GetAllExcludedTransforms` をプレフィックスします。最適化ツールのキャッシュされた除外セット（その `cache_GetAllExcludedTransforms` フィールド）がすでに存在する場合、パッチはそのキャッシュを返します。それ以外の場合はリバースパッチを通じて元のメソッドを呼び出し、最適化ツールのトランスフォームの下にあるすべての `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` を非アクティブなオブジェクトも含めて見つけ、返す前に各コンポーネントの `Transform` とそのすべての子孫を除外セットに追加します。
- マークされたオブジェクトのすべての子孫も追加されるため、コンポーネントを残したい最も上位のオブジェクトに配置すると、そのオブジェクトとその下のすべてが除外されます。
- このページの他のコンポーネントとは違い、`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` は `DontDestroyOnBuild` をオーバーライドして `true` を返すので、ビルド終了時のパッケージのクリーンアップ手順では削除されません。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [アイコンジェネレーター](./Icons.md)
