# MAEX Transform Follower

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

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
