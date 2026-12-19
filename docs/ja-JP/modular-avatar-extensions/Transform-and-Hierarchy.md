# Transform と階層

このページでは、**Modular Avatar EX** メニューから追加されるトランスフォーム、階層、名前、スケール、Animator レイヤーのコンポーネントを扱います:
Transform Lock、Transform Follower、Move To Root、Move To Root Of Reference、New Name、View Position、World Scale、Layer Index Control、MMD Layer Fix。
ほとんどは GameObject に **Add Component &gt; Modular Avatar EX** から追加します。例外は **Layer Index Control** です。これは Animator レイヤーのステートマシンにアタッチする Animator ステートマシンビヘイビアであり、通常の GameObject コンポーネントではありません。

このページの Layer Index Control 以外のすべてのコンポーネントは、共有の `AvatarMaexComponent` から派生しています。インスペクターは UI Toolkit で描画され、セクションの開閉状態はコンポーネントに保存されるため、セクションを切り替えるとプレハブインスタンスが変更済みとしてマークされることがあります。ビルドパスは Modular Avatar の NDMF パイプライン（`io.github.ykysnk.ModularAvatarExtensions`）を通じて実行され、すべての MAEX コンポーネントは PlatformFinish でビルドされたアバターから再び削除されます。Transform Lock と Transform Follower はエディター専用のヘルパーで、ビルドパスをまったく持ちません。

## MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** は、エディターでオブジェクトのローカル位置、回転、スケールを固定します。**Lock** がオンの間、毎回の更新でトランスフォームを書き戻す `[ExecuteInEditMode]` ヘルパーであり、アバター用のランタイムコンストレイントは作成しません。

![MAEX Transform Lock インスペクター](/modular-avatar-extensions/transform-lock.png)

インスペクターには 1 つの折りたたみ可能な **Settings** セクションがあります:

| フィールド | 用途 |
| --- | --- |
| Lock | マスタースイッチ（`isLock`）。オフの間、コンポーネントはトランスフォームに手を加えません。オンにすると以下の値を強制します。 |
| Position | 固定するローカル位置（`lockPosition`）。 |
| Rotation | 固定するローカルオイラー角（`lockRotation`）。 |
| Scale | 固定するローカルスケール（`lockScale`）。 |
| Lock Position | 位置の X、Y、Z ごとの切り替え。 |
| Lock Rotation | 回転の X、Y、Z ごとの切り替え。 |
| Lock Scale | スケールの X、Y、Z ごとの切り替え。 |

値の上には、選択中のすべてのオブジェクトに 1 つの元に戻せる変更として作用する 2 つのボタンがあります:

- **Activate** はオブジェクトの現在のローカル位置、ローカルオイラー角、ローカルスケールをフィールドに記録し、**Lock** をオンにします。
- **Zero** はフィールドを位置 (0, 0, 0)、回転 (0, 0, 0)、スケール (1, 1, 1) にリセットし、**Lock** をオンにします。

エディターでは、`Update` は **Lock** が有効なシーンオブジェクトに対してのみ実行されます。固定された各軸を目標値と比較し、異なる場合にのみローカル位置、回転、スケールを書き込むため、すでに固定されているオブジェクトが毎フレーム書き換えられることはありません。固定された回転値は比較前に 0–360 にラップされます。`localEulerAngles` がその範囲で読み戻されるため、負の角度で無限の書き込みループを防ぎます。

セクションの下に警告が表示されます: *「'Transform Lock' はエディターでのみ動作します。位置をアバターボーンにバインドするには、代わりに 'Bone Proxy' を使用してください。」* ビルドパスはありません。コンポーネントはビルドされたアバターから単に削除されるため、固定されたトランスフォームはエディターがオブジェクトに残した値のままで、ランタイムの振る舞いは残りません。バインドをビルドされたアバターに存在させる必要がある場合は、Modular Avatar の Bone Proxy かコンストレイントラッパーの 1 つを使用してください。

## MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** は、任意のオフセットと軸ごとのロック付きで、オブジェクトをエディター内で別のオブジェクトのトランスフォームに追従させ続けます。Transform Lock と同様に、ビルドパスを持たないエディター専用のヘルパーです。

![MAEX Transform Follower インスペクター](/modular-avatar-extensions/transform-follower.png)

上部に **Activate** と **Zero** があり、その下に **References** セクションと折りたたみ可能な **Settings** セクションが続きます。

| フィールド | セクション | 用途 |
| --- | --- | --- |
| Active | References | 追従のオン/オフ（`isActive`）。オフの間、オブジェクトはその場に留まります。既定はオン。 |
| Target | References | 追従対象のオブジェクト（`reference`、アバタールートから解決される AvatarObjectReference）。 |
| Lock | Settings | オンの間、オフセットは固定されたままで、コンポーネントがオブジェクトをオフセットへ向けて動かし続けます。オフのときは、エディターでオブジェクトを移動するとその移動がオフセットに再ベイクされるため、オブジェクトは配置した場所に留まります。 |
| Position Offset | Settings | ターゲットのローカル空間でのターゲットからのオフセット。ターゲットの回転とスケールが適用されます。 |
| Rotation Offset | Settings | ターゲットの回転の上に適用されるオイラー回転オフセット。 |
| Scale Offset | Settings | ターゲットの lossy（ワールド）スケールに対する乗数。 |
| Lock Position | Settings | 位置の X、Y、Z ごとの切り替え。 |
| Lock Rotation | Settings | 回転の X、Y、Z ごとの切り替え。 |
| Lock Scale | Settings | スケールの X、Y、Z ごとの切り替え。 |
| Position Decimal Places | Settings | 位置の丸め桁数。0–6、既定 4。 |
| Rotation Decimal Places | Settings | 回転の丸め桁数。0–6、既定 4。 |
| Scale Decimal Places | Settings | スケールの丸め桁数。0–6、既定 4。 |

エディターでは、オブジェクトがシーンオブジェクトで **Active** がオンの間、コンポーネントは `Update` を実行します。**Target** を解決してからオフセットを適用します。位置は **Position Offset** に対するターゲットの `TransformPoint`、回転はターゲットの回転にオイラー角の **Rotation Offset** を乗じたもの、スケールはターゲットの lossy スケールに **Scale Offset** を成分ごとに乗じたものです。各結果は対応する桁数設定で丸められ、ロックがオンの軸にのみ、値が実際に変わった場合にだけ書き込まれます。回転の比較には角度の許容誤差を使うため、ラップされたオイラー値によって毎フレームシーンがダーティになることはありません。

**Lock** がオフのとき、コンポーネントは前回の適用以降にオブジェクトが別のものによって移動されたことを検出し、ターゲットに対するオブジェクトの現在のワールド姿勢からオフセットを再計算します。**Lock** がオンのとき、3 つのオフセットフィールドはインスペクターで無効になりますが、ロック軸と小数点スライダーはオフセットではないため編集可能なままです。

ボタンは次のように動作します:

- **Activate** はまず Bone Proxy を探し（後述）、ターゲットに対するオブジェクトの現在の姿勢からオフセットを再計算してから、**Active** と **Lock** の両方をオンにします。利用可能なターゲットがない場合は、オフセットやフラグを変更せずに戻ります。
- **Zero** は位置と回転のオフセットをゼロにし、スケールオフセットを (1, 1, 1) に設定し、**Active** と **Lock** をオンにします。

同じオブジェクトに `ModularAvatarBoneProxy` があってターゲットを持つ場合、コンポーネントの変更フックは Bone Proxy のターゲットを **Target** にコピーし、Bone Proxy のアタッチメントモードを `AsChildKeepWorldPose` に設定します。インスペクターでは、その代わりに **Target** フィールドが非表示になり、情報ボックスが表示されます: *「Bone Proxy コンポーネントが検出されました。ターゲットは Bone Proxy のターゲットに追従します。」* それ以外の場合は、パッケージのオブジェクト参照ピッカーを使って **Target** フィールドが表示されます。

下部に警告が表示されます: *「'Transform Follower' はエディターでのみ動作します。位置をアバターボーンにバインドするには、代わりに 'Bone Proxy' を使用してください。」* ビルドパスはなく、コンポーネントはビルドされたアバターから削除されるため、オブジェクトはエディターが最後に与えたトランスフォームのままです。

## MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** は、アバターのビルド中に、コンポーネントを持つオブジェクトをアバタールートの直下へ移動します。編集可能なフィールドはありません。

![MAEX Move To Root インスペクター](/modular-avatar-extensions/move-to-root.png)

インスペクターには読み取り専用の **New Path** フィールドが表示されます。`<avatar root name>/<object name>` を表示し、オブジェクトに **MAEX New Name** コンポーネントがあり **New Name** が空でなければ、代わりにその新しい名前が表示されます。パスはインスペクターが開いている間、定期的に更新されます。

ビルドステップは **Resolving** フェーズの `MoveToRootPass` で、New Name パスの後、NDMF の `AnimatorServicesContext` 内で実行されます。パスは非アクティブなオブジェクト上のコンポーネントも含め、アバター内のすべての **Move To Root** コンポーネントを検索します。それぞれについて:

- オブジェクトの親がすでにアバタールートである場合は何もしません。
- それ以外の場合、パスは `ObjectPathRemapper` でオブジェクトの現在の仮想パスを記録し、オブジェクトをターゲットにしているアニメーションクリップが追従し続けるようにしてから、オブジェクトをアバタールートの下へ再ペアレントします。オブジェクトはワールド位置を保持します。

コンポーネント自体は PlatformFinish で削除されます。対応する **Move To Root Of Reference** コンポーネントも同じパスで処理されます（下記参照）。

## MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** は、ビルド中に **Target** 参照で指定されたオブジェクトをアバタールートの直下へ移動します。アバター内のどこに配置してもかまわず、移動するのは参照されたオブジェクトです。

![MAEX Move To Root Of Reference インスペクター](/modular-avatar-extensions/move-to-root-of-reference.png)

インスペクターには **References** セクションがあり、以下を含みます:

- **Target**: 親をアバタールートへ移動させるオブジェクト。AvatarObjectReference のパスとして保存されます。
- **New Path**: `<avatar root name>/<target name>` の読み取り専用プレビュー（ターゲットが解決できない場合は `None`）。
- ターゲットが未設定の間は *「アバタールートへ移動するオブジェクトを選択してください。」*、ターゲットパスが設定されると *「このオブジェクトはアバタールートへ移動されます: '{0}'」* と表示され、参照パスを示すヘルプボックス。

ビルドステップは **Resolving** フェーズの `MoveToRootPass` の一部で、New Name の後、`AnimatorServicesContext` 内で実行されます。アバター内のすべての Move To Root Of Reference コンポーネント（非アクティブなものも含む）について:

- 参照パスが空または欠落している場合は **Invalid Reference Path** エラーを報告し、そのコンポーネントをスキップします。
- パスは `AvatarRootTransform.Find` を使ってアバタールートから検索されます。何も見つからない場合は **Reference Path Not Found** エラー（「パス '{0}' に何も見つかりません。」）が報告され、コンポーネントはスキップされます。
- それ以外の場合は、アニメーションパスリマッパー用に参照されたオブジェクトの現在の仮想パスが記録され、そのオブジェクトがアバタールートへ再ペアレントされます。

Move To Root と同様に、コンポーネントは PlatformFinish でビルドされたアバターから削除されます。参照は記録されたパスから解決されるため、参照はアバター内のオブジェクトを指したままにしてください。

## MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** は、アバターのビルド中にオブジェクトの名前を変更しつつ、アニメーションクリップが名前変更後のオブジェクトを指し続けるようにします。

![MAEX New Name インスペクター](/modular-avatar-extensions/new-name.png)

インスペクターには **Settings** セクションがあり、以下を含みます:

- **New Name**: オブジェクトに付ける名前（`newName`）。ツールチップは *「このオブジェクトの新しい名前」* です。フィールドが空のままの場合、エディターで検証されるときにオブジェクトの現在の名前で埋められます。
- **Change in Inspector**: トグル（`changeOnInspector`）で、ラベルは **Change in Inspector**、ツールチップは *「インスペクターで名前を変更」*。オンのとき、エディターで **New Name** を変更するとシーンオブジェクトも即座に名前変更され、Undo（"Change Object Name"）として記録され、オブジェクトとコンポーネントの両方がダーティになります。オフのときは、名前はビルド中にのみ変更されます。

フィールドの下には 2 つの無効なオブジェクトフィールドのプレビュー行があり、現在のオブジェクト、矢印、およびラベルが **New Name** の値である 2 番目のフィールドを表示します。

ビルドステップは **Resolving** フェーズの `NewNamePass` で、`MoveToRootPass` の前、`AnimatorServicesContext` 内で実行されます。アバター内の非アクティブなオブジェクトも含め、すべての New Name コンポーネントを検索します。**New Name** が空のコンポーネントは *「新しい名前が設定されていません。」* を報告してスキップされます。その他のコンポーネントについては、パスはまず `ObjectPathRemapper` でオブジェクトの現在の仮想パスを記録し、その後で新しい名前を割り当てます。パスを先に記録することが、名前変更後もアニメーションクリップが古いパスを指し続けるのではなくオブジェクトに追従できる理由です。コンポーネントは PlatformFinish で削除されます。

## MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** は、エディター内とビルド中の両方で、オブジェクトをアバターのビューポジションに配置します。VRChat SDK の基本パッケージ（`MAEX_VRCSDK3_BASE`）が必要で、その SDK がインストールされていない場合はコンポーネントが存在しません。

![MAEX View Position インスペクター](/modular-avatar-extensions/view-position.png)

インスペクターは、アバターディスクリプタが割り当てられていない間は上部にエラーのヘルプボックスを表示します: *「アバタールートにアバターディスクリプタを追加してください。」* コンポーネントはエディターで検証されるたびに、このオブジェクトの上のアバタールートからアバターディスクリプタを自身で見つけます。入力すべきディスクリプタフィールドはありません。その下の **Settings** セクションには **Lock** があり、ワールド位置のどの軸がビューポジションに追従するかを選ぶ X/Y/Z ごとのスイッチです（既定ですべてオン）。下部の情報ボックスは *「このオブジェクトはビューポジションに追従します。」* と表示します。

エディターでは、`Update` は編集モードのシーンオブジェクトに対して実行されます（Play Mode 中は実行されません）。アバターディスクリプタが見つかると、ワールド空間でのアバターディスクリプタの `ViewPosition` を計算し、**Lock** ビットがオンの軸についてオブジェクトのワールド位置をそこへ移動させ、異なる場合にのみトランスフォームを書き込みます。

ビルドステップは **Generating** フェーズの `ViewPositionPass` で、VRChat Avatar 3.0 ビルド（`VRChatAvatar30`）でのみ有効になり、VRChat SDK 基本パッケージが存在する場合にのみコンパイルされます。アバターに View Position コンポーネントがあるのにアバタールートに `VRC_AvatarDescriptor` がない場合、**Avatar Descriptor Not Found** エラーを報告して停止します。それ以外の場合はディスクリプタのビューポジションを計算し、すべての View Position コンポーネントの Transform のワールド位置をその点に設定します。軸ごとの **Lock** はエディタープレビューにのみ影響します。ビルドはワールド位置全体を書き込みます。コンポーネントは PlatformFinish で削除されます。

## MAEX World Scale

**Add Component &gt; Modular Avatar EX &gt; MAEX World Scale** は、スケールが設定された親を補償して、オブジェクトをワールドスケール 1 に保ちます。エディターでは (1, 1, 1) のワールドスケールに追従するようローカルスケールを更新し、ビルド中はパッケージに同梱されたワールド参照プレハブをソースとするスケールコンストレイントを追加します。

![MAEX World Scale インスペクター](/modular-avatar-extensions/world-scale.png)

インスペクターには 1 つのトグルを持つ **Settings** セクションがあります:

- **Editor Only**: オンのとき、コンポーネントはビルドパスでスキップされ、エディタープレビューのみが適用されます。オフ（既定）のとき、ビルドはランタイムコンストレイントを追加します。

下の情報ボックスは *「このオブジェクトのスケールはワールドスケールに追従します。」* と表示します。

エディターでは、`Update` は **Editor Only** に関係なく、編集モードのシーンオブジェクトに対して実行されます（Play Mode 中は実行されません）。オブジェクトのワールド lossy スケールを (1, 1, 1) にするローカルスケールを計算し、小数点以下 2 桁に丸めて、異なる場合に書き込みます。そのローカルスケールは親の lossy スケールの逆数、親がない場合は (1, 1, 1) です。不均一にスケールされた親による回転とせん断は補償されないため、結果が正確なのは均一にスケールされた親の場合のみです。

ビルドステップは **Generating** フェーズの `WorldScalePass` です。アバター内の **Editor Only** がオフのすべての World Scale コンポーネントを収集します。同梱された `World.prefab` を GUID で読み込み（原点にある `World` という名前のオブジェクトで、トランスフォームは単位行列）、そのアセットが欠落している場合は **World Prefab Not Found** を報告します。残る各コンポーネントについて、オブジェクトにスケールコンストレイントを追加します:

| ビルド環境 | 追加されるコンポーネント | ソースと設定 |
| --- | --- | --- |
| `MAEX_VRCSDK3_BASE` 付きの VRChat SDK 基本パッケージあり | `VRCScaleConstraint` | ソースは `World` プレハブの Transform、weight 1、Locked と IsActive はオン。 |
| VRChat SDK 基本パッケージなし | Unity の `ScaleConstraint` | ソース Transform は `World` プレハブの Transform、weight 1、locked とコンストレイントはアクティブ。 |

どちらの場合も、オブジェクトのワールドスケールは参照ワールドプレハブの単位スケールに追従します。**Editor Only** が有効な場合、コンストレイントは追加されず、コンポーネントは PlatformFinish で削除され、エディタープレビューが書き込んだローカルスケールのみが残ります。コンポーネント自体はビルドされたアバターから削除されます。

## MAEX Layer Index Control

**Layer Index Control** は GameObject コンポーネントではなく Animator ステートマシンビヘイビアです: **Add Component** ではなく、Animator レイヤーのステートマシンの **Add Behaviour** メニューから追加します。アバターのビルドが処理するコントローラーにおいて、そのレイヤーを選択したインデックスへ移動します。クラスは `StateMachineBehaviour` なので、PlatformFinish のコンポーネントクリーンアップではなく、そのビルドパスによって消費・削除されます。

![MAEX Layer Index Control インスペクター](/modular-avatar-extensions/layer-index-control.png)

インスペクター（レイヤーのビヘイビアが選択されているときは Unity の Animator ステートマシンインスペクター内にも埋め込まれます）には以下があります:

| 操作 | 用途 |
| --- | --- |
| Move to Top | **Layer Index** を 0 に設定します。 |
| Move Up | **Layer Index** を減らし、0 で停止します。 |
| Move Down | **Layer Index** を増やします。 |
| Layer Index | ビルド中にこのレイヤーを移動させるレイヤーインデックス（0 が最上層）。 |

3 つのボタンは Undo を記録し、選択中のすべてのコントロールに適用されます。情報ボックスは *「ビルド中、このビヘイビアがアタッチされたアニメーションレイヤーは、選択したレイヤーインデックスへ移動されます。」* と表示します。その下のヒントは *「このビヘイビアをレイヤーのステートマシンにアタッチしてください。インデックス 0 が最上層で、レイヤー数外のインデックスは最も近い有効なインデックスにクランプされます。」* と表示します。

ビルドステップは `LayerIndexControlPass` で、**Optimizing** フェーズの **Modular Avatar の後** に実行されます。VRChat アバター（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）でのみコンパイル・有効化され、`AnimatorServicesContext` を使用します。Modular Avatar がビルドした各コントローラーについて:

- すべてのレイヤーのステートマシンで `ModularAvatarExtensionsLayerIndexControl` ビヘイビアをスキャンします。1 つのレイヤーに 2 つ以上ある場合、非致命的な **Multiple Layer Index Controls** メッセージをログに出力し、最初の 1 つだけを使用します。
- 要求されたインデックスはコントローラーの有効なレイヤー範囲にクランプされます。2 つの制御されたレイヤーが同じターゲットインデックスを要求した場合、後者は非致命的な **Duplicate Layer Index** メッセージでスキップされます。
- 制御されたレイヤーは要求されたインデックスに配置されます。制御されていないすべてのレイヤーは、元の相対順序のまま残りのスロットを埋めます。
- 最後に、すべての Layer Index Control ビヘイビアがレイヤーのステートマシンから削除され破棄されるため、ビルドされたコントローラーには残りません。

## MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** は、Modular Avatar の MMD レイヤーの順序を修正し、アバターが MMD ワールドにいるかどうかを報告するユーザー命名パラメーターを書き込みます。Modular Avatar がそのアバターの MMD レイヤーを作成する場合にのみ適用されます。

![MAEX MMD Layer Fix インスペクター](/modular-avatar-extensions/mmd-layer-fix.png)

インスペクターには 2 つのセクションとヒントがあります:

- **Behaviour**: 情報ボックスは *「ビルド中、Modular Avatar の MMD Control レイヤーと Merge Blend Tree レイヤーがレイヤーインデックス 2 と 3 へ移動されます。欠落しているレイヤーはインデックスを安定させるためダミーレイヤーで埋められます。」* と表示します。
- **MMD Parameters**: 追加/削除フッター付きの並べ替え可能なパラメーターエントリーのリストです。各行には名前フィールドと、Float、Int、Bool から選ぶ型フィールドがあります。リストはパッケージの右クリックメニュー（Remove、Duplicate、Move Up、Move Down）に対応します。情報ボックスは *「各パラメーターは、アバターが MMD ワールドにいない間は 1、いる間は 0 です。状態が float カーブとして書き込まれるため、設定した型に関係なく float として FX コントローラーに追加されます。」* と表示します。
- セクションの下のヒントは *「このアバターのために Modular Avatar が MMD レイヤーを作成する場合にのみ適用されます。」* と表示します。

ビルドステップは `MmdLayerFixPass` で、**Optimizing** フェーズの **Modular Avatar の後** に実行され、VRChat アバター（`MAEX_VRCSDK3_AVATARS`、`VRChatAvatar30`）でのみコンパイル・有効化され、`AnimatorServicesContext` を使用します。

パスは非アクティブなオブジェクト上のものも含め、アバター内のすべての MMD Layer Fix コンポーネントを収集します。なければ戻ります。次にビルドされた FX コントローラーを読み、そのレイヤーから以下を探します:

- `Modular Avatar: MMD Control`（Modular Avatar の MMD 制御レイヤーで、モーションクリップが MMD ワールドを検出します）。
- `ModularAvatar: Merge Blend Tree`（Modular Avatar のマージブレンドツリーレイヤー）。

FX コントローラーがない、またはどちらのレイヤーも見つからない場合は、非致命的な **MMD Layers Not Found** エラーが報告され、パスは戻ります。それ以外の場合:

- **Parameters**: アバター内のすべての MMD Layer Fix コンポーネントのすべてのパラメーターエントリーが結合されます。空の名前は無視され、コンポーネント間で重複する名前は 1 度だけ書き込まれます。MMD Control レイヤーが存在する場合、名前付きの各パラメーターは FX コントローラーに既定値 0 の **Float** として設定され（行が Int や Bool と書いてあっても、コントローラーにすでにそのパラメーターがあっても）、そのパラメーター用に値 1 の定数 float カーブが MMD Control レイヤーの検出モーションクリップに追加されます。したがって、パラメーターは制御レイヤーが実行されている間は 1 を読み取り、Modular Avatar のレイヤーがオフになる MMD ワールドでは 0 にフォールバックします。MMD Control レイヤーにモーションクリップがない場合は、非致命的な **MMD Detection Clip Not Found** エラーがログに出力され、パラメーターは書き込まれません。パラメーターが列挙されているのに MMD Control レイヤーが欠落している場合は、非致命的な **MMD Control Layer Not Found** エラーがログに出力されます。
- **Layer order**: MMD Control レイヤーが現在インデックス 2 より下にある（インデックスが 2 より大きい）場合はインデックス 2 へ移動され、Merge Blend Tree レイヤーが現在インデックス 3 より上にある場合はインデックス 3 へ移動されます。それらのインデックスに到達するためにギャップを埋める必要がある場合、パスは `Modular Avatar EX: MMD Dummy` という名前のダミーレイヤーを、固定インデックスを安定させるための独自のダミー Bool パラメーターと共に挿入します。すでに正しい順序にあるレイヤーはそのまま残されます。

コンポーネント自体は PlatformFinish でビルドされたアバターから削除されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
- [リアクティブオブジェクト](./Reactive-Objects.md)
- [ダイナミクス](./Dynamics.md)
