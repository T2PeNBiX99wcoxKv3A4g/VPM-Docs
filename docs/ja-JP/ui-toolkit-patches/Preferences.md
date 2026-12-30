# 環境設定

Windows では **Edit &gt; Preferences &gt; UI Toolkit Patches**、macOS では **Unity &gt; Preferences &gt; UI Toolkit Patches** を開きます。

![UI Toolkit Patches 環境設定](/ui-toolkit-patches/preferences.png)

ページは **表示の置き換え**、**Project ブラウザー**、**Console**、**プロジェクトと検索ツール**、**メモリと自動クリーンアップ**、**エディター パフォーマンス**に分かれています。ヘッダーの言語ピッカーでパッケージ UI を英語、日本語、簡体字中国語、繁体字中国語から切り替えられます。

## 表示の置き換え

| 設定 | 既定 | 効果 |
| --- | --- | --- |
| Animator ステートマシンインスペクターを上書き | オン | [UI Toolkit Animator ステートマシンインスペクター](./Animator-State-Machine-Inspector.md)を表示します。オフで Unity 標準インスペクター。 |
| Prefab Overrides ウィンドウを上書き | オン | [UI Toolkit Prefab Overrides ウィンドウ](./Prefab-Overrides-Window.md)と [Prefab 比較](./Prefab-Comparison.md)を表示します。オフで Unity 標準ウィンドウ。 |
| Unity 標準ダイアログを置き換え | オフ | `EditorUtility.DisplayDialog` と `DisplayDialogComplex` をブロック式 UI Toolkit ダイアログに置き換えます。[コンテキストメニューとダイアログ](./Context-Menus.md)を参照。 |
| UI Toolkit のコンテキストメニューを使用 | オフ | Unity `GenericMenu`、メニューパス、カスタムのコンテキストポップアップを UI Toolkit メニューに置き換えます。ネイティブのオブジェクトコンテキストメニューとメインメニューバーは対象外です。[コンテキストメニューとダイアログ](./Context-Menus.md)を参照。 |

各トグルは対応エディターの描画時に読まれるため、変更は次回そのエディターを開くか更新したときに反映されます。

## Project ブラウザー

![Project ブラウザーの環境設定](/ui-toolkit-patches/preferences-project-browser.png)

以下のオプションは [Project ブラウザー](./Project-Browser.md)の書き換えに適用されます。

| 設定 | 既定 | 効果 |
| --- | --- | --- |
| Project ブラウザを書き換え（試験版） | オフ | Project ウィンドウの IMGUI 内容を UI Toolkit ビューに置き換えつつ、ネイティブウィンドウホスト、ツールバー拡張、プロジェクトコールバックを維持します。 |
| Project ブラウザーに拡張子を表示 | オン | アセット名に拡張子（`.cs`、`.prefab`、`.asset` など）を付けます。 |
| 行の背景色を交互に表示 | オン | フォルダーツリーとアセット一覧／グリッドの行背景を交互に表示します。 |
| フォルダーとサブアセットの階層線 | オン | フォルダーとサブアセットを結ぶツリーガイド線を描画します。 |
| フォルダー内容アイコンのオーバーレイ | オン | フォルダーアイコンに主要ファイル種別の小アイコンを重ねます。 |
| カスタムアイコンのオーバーレイ | オン | lilEditorToolbox 導入時、その Icon Overlay データにあるアセット別貼り付け画像を描画します。 |
| アセットマーカーの色 | オン | Asset Marker の色をリスト行とグリッドアイコンの着色に使います。 |
| Unitypackage インポートのハイライト | オン | lilEditorToolbox 導入時、そこで選択中 Unitypackage からインポートされたアセットをハイライトし、含むフォルダーの端にも表示します。 |
| Prefab 情報バッジ | オン | Prefab 名の後に種類（Regular、Variant、Variant: 親）のバッジを表示します。 |
| マテリアル Variant バッジ | オン | マテリアルバリアントに親マテリアル名の Variant バッジを表示します。 |
| マテリアル Render Queue バッジ | オン | 各マテリアルの Render Queue 値（`Q: ...`）を表示します。 |
| マテリアル Shader バッジ | オン | 各マテリアルの Shader 名、未対応時は `ERROR MATERIAL` を表示します。 |

Project ブラウザーの外観オプションは既定ですべてオンで、書き換え本体のみ既定オフです。

## Console

![Console の環境設定](/ui-toolkit-patches/preferences-console.png)

上部のトグルは [Console ウィンドウ](./Console-Window.md)の書き換えを制御し、残りの行はログ項目とツールバー状態を設定します。

| 設定 | 既定 | 効果 |
| --- | --- | --- |
| Console ウィンドウを書き換え | オフ | ネイティブ Console ウィンドウの内容を UI Toolkit ビューに置き換えます。 |
| Unity Console 設定と同期 | オフ | 下の Console オプションを Unity ネイティブのフラグと `ConsoleWindowLogLineCount` から読み書きします。オフならパッケージ独自値を使用します。 |
| 折りたたみ | オン | 重複ログを件数バブル付きの 1 ブロックにまとめます。 |
| タイムスタンプを表示 | オン | 各ログブロックに最新発生時刻を表示します。 |
| ログ呼び出しスタックを除去 | 隠しフレームを末尾へ移動 | None はスタックを維持。Strip は `HideInCallstack`／`StackTraceHidden` フレームを除去。Move hidden frames to end は末尾に残し、実際の呼び出し位置を先頭に保ちます。 |
| 等幅フォントを使用 | オフ | Console 項目と詳細テキストに等幅フォントを使います。 |
| ログ行数 | 4 | 1 ブロックあたりの最大表示行数（1–10）。 |
| ログフォントサイズ | 11 | Console ログ項目と詳細テキストのフォントサイズ（8–24）。 |
| Clear on Play／Clear on Build／Clear on Recompile | Unity 設定 | 常に Unity ネイティブ Console フラグを読み書きします。 |
| Error Pause | Unity 設定 | 常に Unity ネイティブ Error Pause を読み書きします。 |

同期がオンの間、**Unity Console 設定と同期** より下の行は環境設定 UI で無効になり、Unity ネイティブ設定に従います。スタック除去モードと **ログフォントサイズ** は常に本パッケージが保存します。

## プロジェクトと検索ツール

![プロジェクトと検索ツールの環境設定](/ui-toolkit-patches/preferences-project-tools.png)

4 つのオプションは既定ですべてオフです。

| 設定 | 効果 |
| --- | --- |
| 高度なオブジェクトピッカーを高速化 | Unity の高度なオブジェクトピッカーからインデックス未使用の Asset Database（All）プロバイダーを除外し、インデックス済みの Project と Hierarchy プロバイダーのみ残します。Unity 組み込みリソースは一覧に出なくなります。 |
| Asset Previewer の再描画ループを修正 | ホバープレビューが毎エディター更新で IMGUI Project ウィンドウを強制再描画するのを止めます。プレビューはマウス追従と離脱時の非表示を保ちます。 |
| Unity Search インデックスを高速化 | Unity 既定 Search インデックスからシリアライズドオブジェクトプロパティを除外します（`p:` プロパティ検索は一致しなくなります）。ファイル、型、ラベル、フォルダー検索は継続し、トグル時にバックグラウンドで再構築します。 |
| Unity Search のフォルダーエラーを修正 | ファイル名が空のフォルダーパス（末尾 `/` など）をフィルターのみのクエリが採点する際の `IndexOutOfRangeException` を修正し、`Failed to get fetch Project provider items` と結果欠落を防ぎます。 |

## メモリと自動クリーンアップ

![メモリと自動クリーンアップの環境設定](/ui-toolkit-patches/preferences-memory.png)

| 設定 | 既定 | 効果 |
| --- | --- | --- |
| 未使用アセットを自動アンロード | オフ | エディターのアイドル中に定期的に `EditorUtility.UnloadUnusedAssetsImmediate(true)` を呼び出します。コンパイル、インポート、再生、ビルド中はスキップします。 |
| クリーンアップ間隔（秒） | 120 | 自動クリーンアップ間隔（15–3600）。1 回の解放が 16 MB 未満のときは間隔が最大 4 倍（上限 3600 秒）まで延長されます。手動クリーンアップや十分な解放でリセットされます。 |
| メモリプレッシャー閾値（MB） | 2048 | 割り当て済みメモリがこの MB を超え、前回クリーンアップから 256 MB 以上増えた場合に追加クリーンアップを実行します（5 秒ごとに確認、最大 30 秒に 1 回）。 |
| クリーンアップ後にワーキングセットを縮小（Windows） | オフ | クリーンアップ後に `SetProcessWorkingSetSize(-1, -1)` を呼び、未使用ページを OS に返します。報告メモリは下がりますが、後でディスクから読み直すことがあります。 |
| 今すぐエディターメモリをクリーンアップ | — | 未使用アセットのアンロードとガベージコレクションをすぐに実行します。**Tools &gt; UI Toolkit Patches &gt; Clean Up Editor Memory** からも実行できます。 |

## エディター パフォーマンス

![エディター パフォーマンスの環境設定](/ui-toolkit-patches/preferences-performance.png)

このセクションのオプションは既定ですべてオフです。

| 設定 | 既定／範囲 | 効果 |
| --- | --- | --- |
| Modular Avatar アーマチュアロックを制限 | オフ | Modular Avatar のアーマチュアロック更新を毎エディター更新ではなく 30 Hz で実行します。ロックプレビュー変形は最大 33 ms 遅れることがあります。 |
| NDMF プロパティモニターを制限 | オフ | NDMF `PropertyMonitor.CheckAllObjects` を 30 Hz で実行します。プロパティ変更は最大 33 ms 遅れることがあります。 |
| Editor 更新レートを制限 | オフ | 編集中の `EditorApplication.update` を制限し、抑制された重いコールバックが他の毎フレーム処理を過剰に動かすのを防ぎます。コンパイル、インポート、再生、ビルド中はスキップします。 |
| Editor 更新レート上限（Hz） | 120、15–240 | 制限有効時の 1 秒あたり最大エディター更新回数。 |
| Asset Import Worker を増やす | オフ | このプロジェクトの Asset Import Worker 希望数を Unity 既定以上に設定します。オフで以前の値に戻します。 |
| Asset Import Worker 数 | 8、1–CPU 数 | このプロジェクトの並列 Asset Import Worker 数。 |
| lilEditorToolbox Hierarchy Polygon Counter を最適化 | オフ | 毎フレームのキャッシュ済みサブツリー数で、Hierarchy 再描画ごとの `GetComponentsInChildren` と `mesh.triangles` 配列確保を置き換えます。ポリゴン数とラベルは維持します。 |
| Mochie Shader Upgrader を最適化 | オフ | Mochie's Unity Shaders 導入時、Shader GUID、バリアント parent、バージョンスタンプでマテリアルファイルを事前選別し、ブロッキングなスキャン／アップグレード進行を Unity バックグラウンド Progress API とキャンセルに置き換えます。 |

## 保存される環境設定

パッケージ設定はすべてユーザー単位で `EditorPrefs` に保存され、コミットされません。接頭辞は `io.github.ykysnk.ui-toolkit-patches.` です。

| キー接尾辞 | 型 | 既定 |
| --- | --- | --- |
| `override-state-machine-inspector` | bool | `true` |
| `override-prefab-overrides-window` | bool | `true` |
| `override-native-dialogs` | bool | `false` |
| `use-ui-toolkit-context-menus` | bool | `false` |
| `rewrite-project-browser` | bool | `false` |
| `project-browser-show-suffix` | bool | `true` |
| `project-browser-alternating-background` | bool | `true` |
| `project-browser-hierarchy-lines` | bool | `true` |
| `project-browser-folder-content-overlay` | bool | `true` |
| `project-browser-icon-overlay` | bool | `true` |
| `project-browser-asset-marker` | bool | `true` |
| `project-browser-unitypackage-highlight` | bool | `true` |
| `project-browser-prefab-info` | bool | `true` |
| `project-browser-material-variant` | bool | `true` |
| `project-browser-material-queue` | bool | `true` |
| `project-browser-material-shader` | bool | `true` |
| `rewrite-console` | bool | `false` |
| `console.sync-with-unity` | bool | `false` |
| `console.collapse` | bool | `true` |
| `console.show-timestamp` | bool | `true` |
| `console.callstack-mode` | int | `2`（Move hidden frames to end） |
| `console.monospace` | bool | `false` |
| `console.max-lines` | int | `4` |
| `console.log-font-size` | int | `11` |
| `speed-up-advanced-object-picker` | bool | `false` |
| `fix-asset-previewer-repaint-loop` | bool | `false` |
| `speed-up-unity-search` | bool | `false` |
| `fix-unity-search-folder-score` | bool | `false` |
| `auto-cleanup-unused-assets` | bool | `false` |
| `auto-cleanup-interval-seconds` | int | `120` |
| `auto-cleanup-memory-threshold-mb` | int | `2048` |
| `trim-working-set-after-cleanup` | bool | `false` |
| `limit-editor-update-rate` | bool | `false` |
| `editor-update-rate-limit-hz` | int | `120` |
| `throttle-modular-avatar-armature-lock` | bool | `false` |
| `throttle-ndmf-property-monitor` | bool | `false` |
| `increase-asset-import-workers` | bool | `false` |
| `asset-import-worker-count` | int | `8` |
| `optimize-lil-editor-toolbox-polygon-counter` | bool | `false` |
| `optimize-mochie-shader-upgrader` | bool | `false` |

選択した UI 言語は `io.github.ykysnk.localization` がパッケージのローカライズ ID で保存します。
