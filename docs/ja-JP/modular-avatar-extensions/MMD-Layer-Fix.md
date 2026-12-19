# MAEX MMD Layer Fix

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
