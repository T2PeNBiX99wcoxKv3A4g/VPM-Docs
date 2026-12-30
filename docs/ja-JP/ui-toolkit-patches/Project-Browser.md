# Project ブラウザー

Project ブラウザーは Project ウィンドウの IMGUI 内容を UI Toolkit ビューに置き換え、ネイティブ Project ウィンドウをホストとして維持します。ツールバー拡張、フォーカス処理、`projectWindowItemOnGUI` コールバックはそのまま動作します。

[環境設定](./Preferences.md)で **Project ブラウザを書き換え（試験版）** を有効にします。既定ではオフで、オフにするとネイティブ Project ウィンドウに戻ります。

![Project ブラウザー：フォルダーツリー、アセット一覧、マーカーとバッジ](/ui-toolkit-patches/project-browser.png)

## レイアウトとツールバー

- 左側の**フォルダーツリー**は Favorites、Tags、Assets、Packages セクションを持ちます。
- **パンくずバー**はクリック可能なフォルダー区切りとサブフォルダーの矢印メニューを持ちます。
- 右側は**アセット一覧またはグリッド**で、下部には選択パスとアイコンサイズスライダーがあります。
- **Create**（`+`）ボタンとドロップダウン、**Back**／**Forward** 履歴ボタン（`Ctrl+[`／`Ctrl+]`）、**Favorite** 切替、**Asset Marker** パレット、**Tags** ボタン。
- クリアボタン付き**検索**フィールドと詳細 Search ウィンドウボタン。検索範囲は **All**、**In Packages**、**In Assets**、**Selected Folder**。タイプ、ラベル、インポートログのフィルターを組み合わせられ、検索を保存できます。
- **非表示パッケージ**の表示切替と件数。状態とフォルダーツリーの幅はプロジェクトごとに保存されます。

## フォルダーツリーと検索

Favorites は Unity ネイティブの保存検索ツリー（All Materials、All Models、All Prefabs、カスタム保存検索）と、ネイティブ `Assets/Add to Favorites` メニューで追加したプロジェクトブックマークを読み込みます。パッケージは表示名で表示されます。展開状態はプロジェクトごとに記憶されます。

フォルダーとサブアセットの階層ガイド線は UI Toolkit で描画されます。展開矢印のない行は接続線がアイコンまで伸び、矢印のある行はそのスペースを確保します。フォルダーアイコンにはフォルダー内の主要ファイル種別の小アイコンを重ねられます。

検索は `AssetDatabase.FindAssets` を使用します。検索中にフォルダーをクリックすると検索を終了してそのフォルダーを開きます。結果行には完全なアセットの場所が表示されます。

## アセット一覧とグリッド

- **リスト／ツリーモード**（スライダー最左、16 px）：折りたたみ可能なサブアセット用のネイティブ矢印と自然なファイル名ソートを持つ UI Toolkit `TreeView`。
- **アイコングリッド**（スライダーを右へ、最大 64 px）：モデル、マテリアルなどの非同期 `AssetPreview` サムネイル。
- 通常閲覧と検索結果は別々のアイコンサイズを保持します（既定：閲覧リスト 16 px、検索グリッド 32 px）。
- **Ctrl + マウスホイール**で現在のアイコンサイズを 4 px 刻みに変更し、スライダーと保存値も更新します。
- 下部バーは選択パス、項目アイコン、サイズスライダーを表示します。

## マーカー、タグ、外観

- **Asset Markers** はプロジェクトごとの色でリスト行とグリッドアイコンを着色します。ツールバーのマーカーパレットはプリセット色と Unity Color Picker を開くカスタム色四角を提供し、**Apply** で選択アセット／フォルダーに設定、**Remove Marker** で解除します。
- **Project Tags** は名前と色（カラーピッカー／16 進値）を持つタグを作成し、選択アセット／フォルダーへの付与・解除、削除を行えます。タグはアセット行の色付きバッジとフォルダーツリーの **Tags** セクションに表示され、タグを選択すると右ペインがそのアセットに絞り込まれます。
- **Prefab Info Badges** は通常／バリアント種別と親を表示し、マテリアル行には **Material Variant**、**Render Queue**（`Q: ...`）、**Shader** バッジが付きます。
- **Folder Content Overlay**、**Custom Icon Overlays**（lilEditorToolbox 導入時は Icon Overlay データを読み込み）、**Alternating Row Backgrounds**、**Folder & Subasset Hierarchy Lines**、**Unitypackage Import Highlight**、**Show File Suffix** は[環境設定](./Preferences.md)で切り替えられます。
- [lilEditorToolbox](https://github.com/lilxyzw/lilEditorToolbox) がインストールされている場合、その Unitypackage セレクターは同じアイコン、インポート履歴、ポップアップ動作を持つ UI Toolkit ツールバーボタンとして表示されます。lilEditorToolbox が未インストールの場合は表示されません。
- lilEditorToolbox がインストールされている場合、書き換え中は二重描画を避けるため lilEditorToolbox 自身の Project Extension IMGUI 描画と asset-marker／unitypackage ツールバーボタンを非表示にします。カスタムのプロジェクト拡張コールバックは引き続き動作します。

## 操作とショートカット

| 操作 | 方法 |
| --- | --- |
| 選択項目を開く | ダブルクリックまたは `Enter` |
| インライン名前変更 | `F2` または `Assets > Rename` コンテキストメニュー |
| 削除 | `Delete`（YKYToolkit 導入時はその削除ダイアログへルーティング） |
| 複製／切り取り／コピー／貼り付け | `Ctrl+D`／`Ctrl+X`／`Ctrl+C`／`Ctrl+V` |
| 表示中の全項目を選択 | `Ctrl+A` |
| 選択解除 | `Shift+D` または空白をクリック |
| 戻る／進む | `Ctrl+[`／`Ctrl+]` |
| 親フォルダーへ移動 | `Backspace` |
| 選択項目を移動 | 矢印キー（グリッドは画面上の位置で移動） |
| 検索結果から選択項目を移動 | 検索フィールドで `Up`／`Down` |
| 検索へフォーカス／クリア | `Ctrl+F`／`Escape` |
| アセット更新 | `Ctrl+R` |
| アイコンサイズ変更 | `Ctrl` + マウスホイールまたは下部スライダー |
| コンテキストメニュー | 行、フォルダーツリー行、または空白を右クリック |

アセットとフォルダーはフォルダーツリー行、リスト行、パンくず区切りへドラッグすると `AssetDatabase.MoveAsset` で移動します。ドラッグは Editor Patcher の Object Shelf など向けにネイティブ `DragAndDrop` 操作も開始します。OS からドロップしたファイルは対象 `Assets` フォルダーへコピーされ、名前衝突には連番が付き、`.unitypackage` はインポート画面を開きます。

ネイティブ `Assets` コンテキストメニューは再描画後に開き、クリックした行がメニューの下でハイライトされます。拡張コールバック（`EditorApplication.projectWindowItemOnGUI` と `projectWindowItemInstanceOnGUI`）はサブアセットを含め、インデント矩形を合わせた `IMGUIContainer` オーバーレイ経由で引き続き呼び出されます。

## フォールバック

[環境設定](./Preferences.md)で **Project ブラウザを書き換え（試験版）** をオフにするとネイティブ Project ウィンドウに戻ります。他の Project ブラウザー外観オプションは次回有効化時のために保存されたままです。
