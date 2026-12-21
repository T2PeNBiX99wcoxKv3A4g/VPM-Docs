# ツール

本来ならメニューを何段もたどる小さな操作をまとめています。

## メンテナンス

| メニュー | 内容 |
|----------|------|
| Tools &gt; YKYToolkit &gt; Clear Shader Cache | Unity のコンパイル済みシェーダーキャッシュを削除します。 |
| Tools &gt; YKYToolkit &gt; Force Clear Temp Files | プロジェクトの `Temp` フォルダを削除します（Unity が再生成します）。 |
| Tools &gt; YKYToolkit &gt; Clear Empty Folder | プロジェクトから空フォルダを削除します。 |
| Tools &gt; YKYToolkit &gt; Allow Async Compilation | バックグラウンドのシェーダーコンパイルを切り替えます。チェックマークが現在の状態を示します。 |
| Assets &gt; YKYToolkit &gt; Asset Backup | 選択中のアセットをタイムスタンプ付きのバックアップフォルダにコピーします。 |
| Assets &gt; YKYToolkit &gt; Asset GUID Copy | 選択中のアセットの GUID をクリップボードにコピーします。 |
| Assets &gt; YKYToolkit &gt; Delete Selected / GameObject &gt; YKYToolkit &gt; Delete Selected | 選択を削除し、削除履歴に記録します。保護されたディレクトリは削除せずに拒否します。 |

## オブジェクト

**Set Object and Tag**（GameObject メニューと Tools メニュー）は、選択を通常のオブジェクトとエディタ専用の
オブジェクトの間で切り替えます。アクティブなオブジェクトは非アクティブにされ、`EditorOnly` タグが付けられます。
そのときに以前のタグとアクティブ状態を記憶し、非アクティブなオブジェクトに対してもう一度実行すると両方が元に戻ります。

## コンポーネント

| メニュー | 内容 |
|----------|------|
| Copy All Components | 選択中のオブジェクトの全コンポーネントをコピーします。 |
| Paste All Components | 別のオブジェクトに貼り付けます。 |
| Paste All Components With Transform | 同じことを行い、コピーした Transform も適用します。 |
| Copy Transform Tree / Paste Transform Tree | 階層全体を Transform とコンポーネントごとコピー/貼り付けします。 |

コピーしたデータはクリップボードを経由するので、シーンやプレハブをまたいで移動できます。

## コンストレイント

| メニュー | 内容 |
|----------|------|
| Convert Unity Constraint To VRC Constraint | Unity のコンストレイントを VRChat 相当のものに置き換えます。 |
| Convert VRC Constraint To Unity Constraint | その逆で、VRChat の外で試作するときに使います。 |

どちらの操作も元に戻せ、コンストレイントの設定は保持されます。

## Unity Resource Monitor

**Tools &gt; YKYToolkit &gt; Unity Resource Monitor** はエディタプロセスをリアルタイム表示し、100 ms ごとに更新されます。CPU
使用率、マネージドヒープの使用量、予約済みメモリ、割り当て済みメモリ、グラフィックスメモリ、予約済みメモリの空き、
テンポラリアロケーターです。各カウンターは現在の値を表示し、ツールチップが何を測っているかを説明します。テスト中は
開いたままにしておいてください。

![Unity Resource Monitor ウィンドウ](/yky-toolkit/resource-monitor.png)

## Discord Rich Presence

Discord SDK の操作（**Initialize / Restart / Shutdown**）は任意のエディタ rich presence
を制御します。エディタのステータスにプロジェクトと現在のシーンが表示されます。SDK はエディタ専用で、ビルドには一切含まれません。[環境設定](./Preferences.md)
の **Discord リッチプレゼンスを有効にする** で接続を完全に切れます。

## イベントリーク検出

**Tools &gt; YKYToolkit &gt; Event Leak Detector** は、開いているシーン、選択中のアセット、プロジェクトのプレハブにあるシリアライズ済み `UnityEvent` パーシスタント呼び出しをスキャンし、ターゲット欠落、メソッド欠落、シグネチャ不一致、重複リスナー、解決できないターゲット型を検出します。詳しくは [イベントリーク検出](./Event-Leak-Detector.md) を参照してください。

## パフォーマンス診断

**Tools &gt; YKYToolkit &gt; Performance Diagnostics** は、大規模なプロジェクトでエディタの動作が重くなる原因を調べるためのエディタウィンドウを開きます。**概要** タブにはリアルタイム指標とメインスレッド停止モニターがあり、**シーン複雑度** と **プロジェクトアセット** はキャンセルできる進行状況バー付きで、開いているシーンとプロジェクトを必要に応じてスキャンします。詳しくは [パフォーマンス診断](./Performance-Diagnostics.md) を参照してください。

## スクリプトブラウザー

**Tools &gt; YKYToolkit &gt; Script Browser** は `Assets/` と `Packages/` の下にある `.cs` スクリプトを別々にスキャンし、フォルダーツリーで閲覧したり、メタデータとソースコードをまたいで検索したり、スクリプトをスクリプトエディターで開いたりできます。詳しくは [スクリプトブラウザー](./Script-Browser.md) を参照してください。

## アバター一括アップローダー

**Tools &gt; YKYToolkit &gt; Avatar Batch Uploader** は、Avatar Upload Settings コンポーネントを持つアバターのうちシーンに配置されたものを一覧化し、プロジェクトタグと検索で絞り込み、Windows、Android、iOS 向けに一括アップロードします。サムネイルの自動撮影、持ち越し再試行、中断ボタン、クラッシュ復旧に対応し、進行状況、結果、コピーできるログも表示します。詳しくは [アバター一括アップローダー](./Avatar-Batch-Uploader.md) を参照してください。

## アセットツール

- [**フォルダアイコン**](./Folder-Icons.md): フォルダ内に `FolderIcon.asset` と `FolderIcon.<ext>` として保存されるカスタムのプロジェクトウィンドウアイコンを割り当て、外部画像をインポートし、専用のインスペクターからアイコンを編集します。
- [**テクスチャコンテナ**](./Texture-Containers.md): レイヤーや詰め込んだマスクチャンネルから `Texture2D` を生成する `.ykytexcontainer` と `.ykymaskcontainer` アセットを作成します。テクスチャの全オプションとプラットフォームごとの上書きに対応します。
- [**Animator パラメーターカーブ**](./Animator-Parameter-Curves.md): ルートの Animator パラメーターカーブを編集し、フレームにキーを追加・更新し、キーの値をインラインで変更します。

## 設定

- **Tools &gt; YKYToolkit &gt; Preferences** では言語、アクセントカラー、一般のトグル（[パッケージインポート](./Package-Import.md)
  ウィンドウの切り替えを含む）、[パッケージセキュリティルール](./Package-Security-Rules.md) へのショートカット、削除保護、
  履歴の上限を設定できます。[環境設定](./Preferences.md) を参照してください。
- **Tools &gt; YKYToolkit &gt; Package Security Rules** は、グローバルのリモートルールリンクとプロジェクトルールを管理する
  ルールマネージャーを開きます。[パッケージセキュリティルール](./Package-Security-Rules.md) を参照してください。
- **Tools &gt; YKYToolkit &gt; Import Watcher Settings** はインポートのハイライト設定だけを開きます。[インポートウォッチャー](./Import-Watcher.md)
  を参照してください。
