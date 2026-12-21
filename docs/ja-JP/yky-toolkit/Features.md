# 機能一覧

ツールキットが追加するものを、表示される場所ごとにまとめました。詳細はリンク先のページにあります。

## ウィンドウ

- [**UPM インストーラー**](./UPM-Installer.md) — UPM パッケージのインストール、削除、更新。プロジェクトごとの
  パッケージリストの保存。リストを JSON としてコピーするメーカー。新しいバージョンのあるパッケージだけを追加する
  更新確認。
- [**パッケージインポート**](./Package-Import.md) — Unity の Import Unity Package ダイアログを UI Toolkit ウィンドウに
  置き換えます。パッケージツリー、テクスチャ、マテリアル、モデル、プレハブ、テキストのプレビュー、およびインポート前の
  静的セキュリティスキャンを表示します。
- [**パッケージセキュリティルール**](./Package-Security-Rules.md) — パッケージのセキュリティスキャンの元になる JSON 駆動の
  静的ルール。同梱の 52 個の組み込みルール、プロジェクトごとのルール、旧ルールローダー、グローバルなリモートルールリンクに対応。
- [**インポートウォッチャー**](./Import-Watcher.md) — エディタセッションごとに、Unity がインポートしたアセットのログ。
  日付と時刻でまとめます。検索、再読み込み、クリア。存在しないアセットは赤で表示。
- [**Import Watcher Settings**](./Import-Watcher.md) — ハイライト色と持続時間、拡張子ごとの色、履歴のサイズ。
- [**Delete History**](./Import-Watcher.md) — セッション中に削除または再作成されたパス。パス、GUID、拡張子、
  時刻。どちらの値もコピーできます。設定できる記録数の上限。
- [**Unity Resource Monitor**](./Tools.md) — 100 ms ごとに更新される 7 つのカウンター。
- [**Transform Expression Help**](./Transform-Inspector.md) — すべての式を検索できるチートシート。クリックで
  コピーできる例付き。
- [**フォルダアイコン**](./Folder-Icons.md) — フォルダごとのプロジェクトウィンドウアイコンを、そのフォルダ内に
  `FolderIcon.asset` と `FolderIcon.<ext>` として保存して割り当てます。外部画像のインポートと専用のアセット
  インスペクター付き。
- [**テクスチャコンテナ**](./Texture-Containers.md) — レイヤーや詰め込んだマスクチャンネルから `Texture2D` を生成する
  `.ykytexcontainer` と `.ykymaskcontainer` アセット。高度なテクスチャ設定とプラットフォームごとの上書き付き。
- [**Animator パラメーターカーブ**](./Animator-Parameter-Curves.md) — ルートの Animator パラメーターカーブを編集し、
  フレームにキーを追加し、キーの値をインラインで変更します。ライブ更新付き。
- [**イベントリーク検出**](./Event-Leak-Detector.md) — 開いているシーン、選択中のアセット、プレハブのシリアライズ済み
  UnityEvent パーシスタントリスナーを検査し、ターゲット欠落、メソッド欠落、シグネチャ不一致、重複、解決できない型を
  検出します。
- [**パフォーマンス診断**](./Performance-Diagnostics.md) — エディタの重さを調べるリアルタイム指標、メインスレッド
  停止モニター、必要に応じて実行するシーン複雑度とプロジェクトアセットのスキャン。
- [**スクリプトブラウザー**](./Script-Browser.md) — `Assets/` と `Packages/` の `.cs` スクリプトを別々に
  スキャンし、フォルダーツリー、メタデータとソースコードの検索、詳細ペインで閲覧します。
- [**アバター一括アップローダー**](./Avatar-Batch-Uploader.md) — エディタ専用の Avatar Upload Settings コンポーネントに
  アバターごとのアップロード用メタデータを保存し、プロジェクトタグ付きでシーンに配置されたアバターを一覧化し、
  サムネイルの自動撮影、持ち越し再試行、中断ボタン、クラッシュ復旧、進行状況と結果付きで Windows、Android、iOS 向けに一括アップロードします。
- [**環境設定**](./Preferences.md) — 言語、アクセントカラー、一般のトグル、パッケージセキュリティルールへの入口、
  削除保護、2 つの履歴の上限。

## Tools メニュー

- **Clear Shader Cache** — Unity のコンパイル済みシェーダーキャッシュを削除します。
- **Force Clear Temp Files** — プロジェクトの `Temp` フォルダを削除します。Unity が再生成します。
- **Clear Empty Folder** — 確認と件数の表示のあと、空のフォルダを削除します。
- **Allow Async Compilation** — バックグラウンドのシェーダーコンパイル。チェックマークが現在の状態を示します。
- **Set Object and Tag** — 選択を通常のオブジェクトとエディタ専用のオブジェクトの間で切り替えます。
- **Discord SDK Initialize / Restart / Shutdown** — 任意のエディタ rich presence を制御します。

## Assets メニュー

- **Asset Backup** — 選択中のアセットをタイムスタンプ付きのバックアップフォルダにコピーします。
- **Asset GUID Copy** — 選択中のアセットの GUID をコピーします。
- **Delete Selected** — 確認ダイアログを経て削除し、パスを削除履歴に記録します。

## Create メニュー

- **Texture Container** と **Mask Texture Container** は `Assets > Create > YKYToolkit` の下に
  `.ykytexcontainer` / `.ykymaskcontainer` アセットを作成します。

## Animator パラメーターカーブ

`Animator Parameter Curves` は `Tools > YKYToolkit`、`Assets > YKYToolkit`、および Animation ウィンドウのタブの
コンテキストメニュー（`YKY Toolkit > Animator Parameter Curves...`）から利用できます。

## GameObject とコンポーネントのメニュー

- **Set Object and Tag** — オブジェクトを非アクティブにして `EditorOnly` タグを付け、以前のタグとアクティブ状態を
  記憶します。もう一度実行すると両方が元に戻ります。
- **Copy All Components** / **Paste All Components** — あるオブジェクトのすべてのコンポーネントを別のオブジェクトへ
  移します。
- **Paste All Components With Transform** — 同じことに加えて Transform も貼り付けます。
- **Copy Transform Tree** / **Paste Transform Tree** — Transform とコンポーネントごと階層全体をコピー/貼り付け
  します。
- **Convert Unity Constraint To VRC Constraint** / **Convert VRC Constraint To Unity Constraint** — 設定を保った
  まま 2 種類のコンストレイントを入れ替えます。
- **Delete Selected** — Assets メニューと同じ削除操作です。

## Transform インスペクター

既定の Transform インスペクターは、拡張されたものに置き換わります:

- **ローカル座標系** と **ワールド座標系** のカード。それぞれに位置、回転、スケールがあります。
- どのフィールドでも使える四則演算: `2 + 3`、`10 / 4`、`1.5 * 2`。結果は選択中のすべてのオブジェクトに
  適用されます。
- 入力中に式の候補を表示し、`↑`/`↓`、Enter、Tab で選べます。
- カード全体とプロパティ単体のコピー、貼り付け、ランダム、リセット。
- スケールのリンクボタンで比率の固定を切り替えます。
- 整列: 基準モード（ピボット、下端、中心）、**親に合わせる**、レイキャストによる **地面に合わせる**、
  **親を解除**。
- **Transform をロック** はそのオブジェクトのインスペクター全体を無効にします。
- コピーボタン付きの **ヒエラルキーパス**。
- 位置、回転、スケールの **小数点以下の桁数**（`-1` で丸めを無効）。
- **デフォルトUI** はプレハブのオーバーライド用に Unity 自身のインスペクターを展開します。
- 共通の値を表示し、値が異なる箇所は `—` になる複数選択編集。どの変更も `Undo` を通ります。

## プロジェクトウィンドウ

- インポートされたアセットはハイライト色で一瞬塗られ、フェードアウトします。
- ファイル拡張子ごとに色を設定でき、アイコン表示ではアイコンの枠として、リスト表示では下線として表示されます。
- ファイルを受け取ったフォルダも強調表示されます。
- フォルダには、そのフォルダ内に `FolderIcon.asset` と `FolderIcon.<ext>` として保存されるカスタムアイコンを
  付けられます。[フォルダアイコン](./Folder-Icons.md) を参照してください。

## エディタの動作

- **パッケージインポートウィンドウ**: `.unitypackage` を開くと、プレビューと静的な [パッケージセキュリティルール](./Package-Security-Rules.md)
  スキャン付きの [パッケージインポートウィンドウ](./Package-Import.md) が使われます。High/Critical の検出は明示的に上書き
  しない限りインポートをブロックします。[環境設定](./Preferences.md) で切り替えると Unity のダイアログに戻ります。
- **削除保護**: `Assets` と `Packages` は常に削除を拒否し、追加のディレクトリは
  [環境設定](./Preferences.md) で追加できます。
- **削除の確認**: ダイアログは削除されるものを一覧し、オフにもできます。
- **バックグラウンドのシェーダーコンパイル** はメニューからも環境設定からも切り替えられます。
- **Discord リッチプレゼンス** はプロジェクトと現在のシーンを表示し、完全にオフにできます。
- **翻訳されたウィンドウ**: 英語、日本語、簡体字中国語、繁体字中国語。環境設定で切り替えます。
- **アクセントカラー**: すべてのウィンドウと Transform インスペクターの見出し、強調、ボタンに使う 1 つの色。
