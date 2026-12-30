# 概要

UI Toolkit Patches は、選択した Unity の IMGUI エディターを UI Toolkit ビューに置き換えつつ、Unity のデータ、操作、フォールバックを維持する編集専用の VPM パッケージです。任意の Project ブラウザー／Console 書き換え、UI Toolkit コンテキストメニュー／ダイアログ、エディターメモリ・パフォーマンスツールも追加します。

Unity 2022.3 向けで、ネイティブエディターと併用できます。パッケージは描画のみを置き換えるため、適用、元に戻す、Undo、シリアル化は Unity 側で処理されます。パッチでエラーが起きた場合はネイティブ IMGUI ビューが表示されます。

## 含まれる機能

| 機能 | 内容 |
| --- | --- |
| [Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md) | `AnimatorStateMachine` のインスペクターを UI Toolkit のビヘイビア一覧、ヘッダー操作、コンテキストメニューに置き換えます。 |
| [Prefab Overrides ウィンドウ](./Prefab-Overrides-Window.md) | Prefab Overrides ポップアップを UI Toolkit のオーバーライドツリーと Revert／Apply 操作に置き換えます。 |
| [Prefab 比較](./Prefab-Comparison.md) | オーバーライド比較ポップアップを、UI Toolkit と IMGUI のコンポーネントエディターをホストするスクロール可能な UI Toolkit ビューに置き換えます。 |
| [Project ブラウザー](./Project-Browser.md) | フォルダーツリー、検索、マーカー、タグ、バッジ、ショートカット、ドラッグ＆ドロップ、保存設定を備えた Project ウィンドウの任意書き換え。 |
| [Console ウィンドウ](./Console-Window.md) | 検索、重複折りたたみ、クリック可能なファイルパス、スタックモード、サイズ変更可能な詳細パネルを備えた Console の任意書き換え。 |
| [コンテキストメニューとダイアログ](./Context-Menus.md) | Unity のコンテキストポップアップとブロッキング `EditorUtility` ダイアログの任意 UI Toolkit 置き換え。 |
| [環境設定](./Preferences.md) | すべての表示置き換え、Project ブラウザー／Console オプション、検索・メモリ・パフォーマンスツール、言語選択を備えた **Preferences &gt; UI Toolkit Patches** を追加します。 |

入口と操作の完全な一覧は[機能一覧](./Features.md)、設定は[環境設定](./Preferences.md)を参照してください。

ほとんどの表示置き換えは既定で有効で、Project ブラウザー、Console、UI Toolkit コンテキストメニュー、ネイティブダイアログ置き換えは任意です。

## 要件

- Unity 2022.3 以降。
- 編集専用：エディタービューとパッチを追加し、ランタイムコンポーネントは追加しません。
- インストールには ALCOM や VPM CLI などの VPM クライアントを推奨します。

## 依存関係

| パッケージ | 理由 |
| --- | --- |
| `io.github.ykysnk.utils` | パッチで使うリフレクションヘルパー、パッチローダー基底クラス、カスタムダイアログ、エディターヘルパー。 |
| `io.github.ykysnk.localization` | ローカライズされたメニュー項目、環境設定ラベル、言語選択。 |
