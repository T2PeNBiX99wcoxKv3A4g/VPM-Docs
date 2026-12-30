# 機能一覧

このページは UI Toolkit Patches が置き換える主なビューと各ビューで使える操作の一覧です。詳細、オプション、スクリーンショットは各リンク先を参照してください。

## Animator ステートマシンインスペクター

入口：Animator ウィンドウで単一の `AnimatorStateMachine`（レイヤーやサブステートマシンなど）を選択します。[Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md)を参照。

- 折りたたみ、アイコン、展開状態の記憶、**?**・プリセット・**⋮** ヘッダーボタンを備えた UI Toolkit ビヘイビア一覧。
- Unity ネイティブのビヘイビアピッカーを使う **Add Behaviour** ボタン。
- UI Toolkit コンポーネント本体（`CreateInspectorGUI()` または `IEmbeddedInspector`）と `IMGUIContainer` 内の IMGUI フォールバック。
- トランジションエディターがある場合は上部に表示。
- ビヘイビアのコンテキストメニュー：Edit Script、Reset、Save changes in PlayMode、Remove、Move Up、Move Down、Copy、Paste Behaviour As New、Paste Behaviour Values。
- ビヘイビア変更やエディター無効化で更新し、エラー時はネイティブインスペクターへ自動フォールバック。

## Prefab Overrides ウィンドウと Prefab 比較

入口：Prefab インスタンスの Overrides メニューを開き、行を選択して比較を開きます。[Prefab Overrides ウィンドウ](./Prefab-Overrides-Window.md)と [Prefab 比較](./Prefab-Comparison.md)を参照。

- Prefab インスタンスとコンテキスト、警告ボックス、未使用オーバーライドボタンを含むヘッダー。
- アイコン、複数選択、展開・選択行の保持を備えたオーバーライドツリー。
- Revert All、Apply All、Revert Selected、Apply Selected。
- Prefab Source と Override 列、Revert と Apply ドロップダウン、UI Toolkit／IMGUI コンポーネント本体、プロパティコンテキストメニューを保持した比較ポップアップ。
- Escape で閉じ、1 行選択で比較を開き、複数選択または無選択で非表示。

## Project ブラウザー

入口：[環境設定](./Preferences.md)で **Project ブラウザを書き換え（試験版）** を有効化。[Project ブラウザー](./Project-Browser.md)を参照。

- Favorites、Tags、Assets、Packages を含むフォルダーツリーとパンくずナビゲーション。
- 検索範囲、タイプ／ラベル／ログフィルター、保存検索、非表示パッケージ切替。
- リスト／ツリーとグリッド表示、独立アイコンサイズ、サブアセット、非同期プレビュー、**Ctrl + マウスホイール**ズーム。
- Asset Markers、Project Tags、フォルダー内容オーバーレイ、カスタムアイコンオーバーレイ、Prefab／マテリアルバッジ、階層線、Unitypackage ハイライト。
- インライン名前変更、Create メニュー、ドラッグ＆ドロップ移動／コピー／インポート、ネイティブコンテキストメニュー、ショートカット、拡張コールバック。

## Console ウィンドウ

入口：[環境設定](./Preferences.md)で **Console ウィンドウを書き換え** を有効化。[Console ウィンドウ](./Console-Window.md)を参照。

- Clear ドロップダウン、Collapse、Error Pause、Editor／プレイヤードロップダウン、Settings メニュー、検索、重要度カウンターを含むツールバー。
- 重要度アイコン、重複数バブル、タイムスタンプ、設定可能な行数制限、最新発生時刻順のログ一覧。
- Copy Log、Open Source、折り返し、コピー可能文字、クリック可能ファイルリンクを備えたサイズ変更可能な詳細パネル。
- コンテキストメニュー、キーボード選択／ショートカット、スタック除去モード（None、Strip、Move hidden frames to end）、フォントサイズ設定。

## コンテキストメニューとダイアログ

入口：[環境設定](./Preferences.md)で **Use UI Toolkit Context Menus** または **Override Native Unity Dialogs** を有効化。[コンテキストメニューとダイアログ](./Context-Menus.md)を参照。

- `GenericMenu`、メニューパス／カスタムポップアップを UI Toolkit に置き換え。サブメニュー、区切り線、ショートカット、チェック／無効状態、開閉トランジションに対応。
- `EditorUtility.DisplayDialog` と `DisplayDialogComplex` を UI Toolkit のブロッキングダイアログに置き換え。
- ネイティブオブジェクトコンテキストメニューとメインメニューバーは対象外。

## 環境設定とエディターツール

入口：Windows の **Edit &gt; Preferences &gt; UI Toolkit Patches** または macOS の **Unity &gt; Preferences &gt; UI Toolkit Patches**。[環境設定](./Preferences.md)を参照。

- Animator、Prefab Overrides、ネイティブダイアログ、コンテキストメニューの表示置き換えトグル。
- Project ブラウザーと Console の書き換えとオプション。
- プロジェクト＆検索ツール：オブジェクトピッカー高速化、Asset Previewer 再描画修正、Unity Search インデックスとフォルダースコア修正。
- メモリ＆自動クリーンアップ：自動／手動の未使用アセットクリーンアップ、間隔、メモリプレッシャー閾値、Windows ワーキングセット縮小。
- エディターパフォーマンス：Modular Avatar アーマチュアロックと NDMF プロパティモニターの間引き、エディター更新レート制限、Asset Import Worker 数、lilEditorToolbox ポリゴンカウンター、Mochie Shader Upgrader 最適化。
