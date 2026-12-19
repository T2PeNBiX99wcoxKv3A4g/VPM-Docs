# 概要

UI Toolkit Patches は、選択した Unity の IMGUI エディタを、Unity 独自のデータ、アクション、フォールバックを維持したまま UI Toolkit ビューに置き換えるエディタ専用の VPM パッケージです。

Unity 2022.3 向けに設計され、Unity 標準のエディタと併用して動作します。パッケージが上書きするのは描画のみなので、適用、元に戻す、Undo、シリアライズは Unity 側の処理のままです。パッチでエラーが発生した場合は、代わりに標準の IMGUI ビューが表示されます。

## 含まれるもの

| 機能 | 内容 |
| --- | --- |
| [Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md) | `AnimatorStateMachine` を対象とするインスペクターを、UI Toolkit のビヘイビア一覧、ヘッダー操作、コンテキストメニューに置き換えます。 |
| [プレハブオーバーライドウィンドウ](./Prefab-Overrides-Window.md) | Unity の Prefab Overrides ポップアップを、UI Toolkit のオーバーライドツリーと元に戻す/適用操作に置き換えます。 |
| [プレハブ比較](./Prefab-Comparison.md) | オーバーライド比較ポップアップを、UI Toolkit と IMGUI のコンポーネントエディタをホストするスクロール可能な UI Toolkit ビューに置き換えます。 |
| [環境設定](./Preferences.md) | 各オーバーライドを無効にし、UI の言語を選ぶための **Preferences &gt; UI Toolkit Patches** を追加します。 |

詳細なエントリーポイント、操作、`EditorPrefs` キーの一覧は [機能一覧](./Features.md) を参照してください。

## 要件

- Unity 2022.3 以降。
- エディタ専用: パッケージはエディタビューとパッチを追加し、ランタイムコンポーネントは追加しません。
- インストールには ALCOM や VPM CLI などの VPM クライアントを推奨します。

## 依存関係

| パッケージ | 理由 |
| --- | --- |
| `io.github.ykysnk.utils` | パッチが使用するリフレクションヘルパー、パッチローダーの基底クラス、エディタヘルパー。 |
| `io.github.ykysnk.localization` | ローカライズされたメニュー項目、環境設定ラベル、言語セレクター。 |
