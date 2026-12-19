# MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** は、エディター内とビルド中の両方で、オブジェクトをアバターのビューポジションに配置します。VRChat SDK の基本パッケージ（`MAEX_VRCSDK3_BASE`）が必要で、その SDK がインストールされていない場合はコンポーネントが存在しません。

![MAEX View Position インスペクター](/modular-avatar-extensions/view-position.png)

インスペクターは、アバターディスクリプタが割り当てられていない間は上部にエラーのヘルプボックスを表示します: *「アバタールートにアバターディスクリプタを追加してください。」* コンポーネントはエディターで検証されるたびに、このオブジェクトの上のアバタールートからアバターディスクリプタを自身で見つけます。入力すべきディスクリプタフィールドはありません。その下の **Settings** セクションには **Lock** があり、ワールド位置のどの軸がビューポジションに追従するかを選ぶ X/Y/Z ごとのスイッチです（既定ですべてオン）。下部の情報ボックスは *「このオブジェクトはビューポジションに追従します。」* と表示します。

エディターでは、`Update` は編集モードのシーンオブジェクトに対して実行されます（Play Mode 中は実行されません）。アバターディスクリプタが見つかると、ワールド空間でのアバターディスクリプタの `ViewPosition` を計算し、**Lock** ビットがオンの軸についてオブジェクトのワールド位置をそこへ移動させ、異なる場合にのみトランスフォームを書き込みます。

ビルドステップは **Generating** フェーズの `ViewPositionPass` で、VRChat Avatar 3.0 ビルド（`VRChatAvatar30`）でのみ有効になり、VRChat SDK 基本パッケージが存在する場合にのみコンパイルされます。アバターに View Position コンポーネントがあるのにアバタールートに `VRC_AvatarDescriptor` がない場合、**Avatar Descriptor Not Found** エラーを報告して停止します。それ以外の場合はディスクリプタのビューポジションを計算し、すべての View Position コンポーネントの Transform のワールド位置をその点に設定します。軸ごとの **Lock** はエディタープレビューにのみ影響します。ビルドはワールド位置全体を書き込みます。コンポーネントは PlatformFinish で削除されます。

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
