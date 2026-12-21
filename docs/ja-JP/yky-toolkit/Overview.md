# 概要

YKY Toolkit は、日常の Unity 作業のためのエディタウィンドウとコンテキストメニュー操作の詰め合わせです。パッケージのインストール、インポートの監視、メモリの監視、キャッシュの掃除、Transform
の編集などを行います。

すべて **Tools &gt; YKYToolkit** の下にあり、コンテキスト操作は **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit**
、およびコンポーネントのコンテキストメニューにあります。[機能一覧](./Features.md) にすべてを載せています。

## 含まれるもの

| ウィンドウ | 内容 |
|------------|------|
| [UPM インストーラー](./UPM-Installer.md) | UPM パッケージのインストール、削除、更新と、再利用できるパッケージリストの管理。 |
| [パッケージインポート](./Package-Import.md) | Unity の Import Unity Package ダイアログを、プレビューと静的セキュリティスキャン付きで置き換えます。 |
| [パッケージセキュリティルール](./Package-Security-Rules.md) | インポートのセキュリティスキャンの元になる JSON ルール。プロジェクトルールとグローバルのリモートリンクに対応。 |
| [インポートウォッチャー](./Import-Watcher.md) | 何が、いつ、どこからインポートされたかを記録し、拡張子ごとに新しいアセットを強調表示します。 |
| [フォルダアイコン](./Folder-Icons.md) | フォルダごとに、そのフォルダ内へ `FolderIcon.asset` とテクスチャとして保存されるアイコンを割り当てます。 |
| [テクスチャコンテナ](./Texture-Containers.md) | 合成したレイヤーや詰め込んだマスクチャンネルから `Texture2D` アセットを生成します。 |
| [Animator パラメーターカーブ](./Animator-Parameter-Curves.md) | ルートの Animator パラメーターカーブ、キー、値を直接編集します。 |
| [イベントリーク検出](./Event-Leak-Detector.md) | 欠落・古い・不一致・重複した UnityEvent パーシスタントリスナーを見つけます。 |
| [パフォーマンス診断](./Performance-Diagnostics.md) | エディタのリアルタイム指標、メインスレッド停止の監視、シーンとプロジェクトアセットのスキャン。 |
| [スクリプトブラウザー](./Script-Browser.md) | Assets と Packages の C# スクリプトを閲覧・検索します。 |
| [アバター一括アップローダー](./Avatar-Batch-Uploader.md) | アバターのアップロード用メタデータを保存し、シーンに配置されたアバターを一覧化して Windows、Android、iOS 向けに一括アップロードします。 |
| Delete History | セッション中に削除・再作成されたアセットを一覧します。 |
| Unity Resource Monitor | エディタプロセスのメモリと CPU をリアルタイム表示します。 |
| [ツール](./Tools.md) | キャッシュの掃除、アセットのバックアップ、GUID のコピー、コンストレイントの変換、コンポーネントのコピー/貼り付け。 |
| [Transform インスペクター](./Transform-Inspector.md) | 数式、整列、クリップボード、ロックを備えた拡張 Transform インスペクター。 |
| Transform Expression Help | 式の構文のチートシート。検索とコピーできる例があります。 |
| [環境設定](./Preferences.md) | 言語、アクセントカラー、削除保護、パッケージインポートのトグル、ルールへの入口、履歴の上限。 |

ウィンドウの文字列は翻訳されます。言語の選択は [環境設定](./Preferences.md) ページの最初のカードにあります。

## 依存関係

| パッケージ | 理由 |
|------------|------|
| `io.github.ykysnk.utils` | インスペクターの基底クラス、GUI ヘルパー、UPM クライアント。 |
| `io.github.ykysnk.localization` | エディタの文字列。ウィンドウは翻訳されています。 |

どちらも VPM 依存で、自動的に解決されます。VRChat Avatars SDK（`com.vrchat.avatars`）は任意で、[アバター一括アップローダー](./Avatar-Batch-Uploader.md) を使う場合にのみ必要です（自動ではインストールされません）。`jp.lilxyzw.editortoolbox` は任意で、`.unitypackage` のインポートには必要ありません。
ツールキットは Unity の Import Unity Package ダイアログを独自の [パッケージインポートウィンドウ](./Package-Import.md) に置き換えており、
[環境設定](./Preferences.md) でオフにすると Unity のダイアログに戻せます。lilxyzw が提供する CC0 VRChat コンポーネント
アイコンはツールキットに同梱されているため、アイコンの置き換えと [コンポーネントアイコン](./Preferences.md) のマッピングは
なしでも動作します。
