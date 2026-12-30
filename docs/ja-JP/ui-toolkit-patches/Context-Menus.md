# コンテキストメニューとダイアログ

環境設定には Unity のネイティブ UI をさらに UI Toolkit に置き換える 2 つの任意トグル **Use UI Toolkit Context Menus** と **Override Native Unity Dialogs** があります。どちらも既定ではオフです。

![セクション、サブメニュー、無効項目を含む UI Toolkit コンテキストメニュー](/ui-toolkit-patches/context-menu.png)

## UI Toolkit コンテキストメニュー

**Use UI Toolkit Context Menus** をオンにすると、Unity の `GenericMenu` ポップアップ、メニューパス由来のコンテキストポップアップ、カスタム `DisplayCustomMenu` ポップアップが UI Toolkit メニューウィンドウに置き換わります。

- サブメニューはそれぞれ専用のポップアップウィンドウで開き、空白背景を残しません。
- メニュー項目はアイコン、チェック状態、有効／無効状態、ショートカット、区切り線を保持します。
- 区切り線は Unity ネイティブメニューと同様に項目の優先度グループに従って自動挿入されます。
- サブメニューの親項目へホバーすると子メニューが開き、ポインターを外すと閉じます。`Escape` または外側クリックで短い閉じるトランジションとともにメニュー連鎖を閉じます。
- ポップアップは USS のフェード／スライドインで開きます。

ネイティブのオブジェクトコンテキストメニューと Unity メインメニューバーのドロップダウンは対象外で、ネイティブ UI のままです。

## Unity ネイティブダイアログ

**Override Native Unity Dialogs** をオンにすると、`EditorUtility.DisplayDialog` と `EditorUtility.DisplayDialogComplex` がブロック式のカスタム UI Toolkit ダイアログに置き換わります。ダイアログはタイトル、メッセージ、同じ主・副・キャンセルボタンを表示し、ネイティブ呼び出しと同じ結果（`true`／`false` または複雑ダイアログの選択インデックス）を返します。

オプションがオフの場合、または代替ダイアログを作成できない場合は Unity ネイティブダイアログが表示されます。

2 つのトグルと保存される `EditorPrefs` キーは[環境設定](./Preferences.md)を参照してください。
