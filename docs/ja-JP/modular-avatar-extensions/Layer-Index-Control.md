# MAEX Layer Index Control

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

## 関連項目

- [概要](./Overview.md)
- [インストール](./Installation.md)
