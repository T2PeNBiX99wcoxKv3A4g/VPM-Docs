# Console ウィンドウ

Console 書き換えは Unity ネイティブの Console ウィンドウ内容を UI Toolkit ビューに置き換えつつ、ネイティブ Console ウィンドウ、タブ、ログストアを維持します。検索、重複ログの折りたたみ、クリック可能なファイルパス、エントリー行数制限、サイズ変更可能な詳細パネル、ログフォントサイズを追加します。

[環境設定](./Preferences.md)で **Console ウィンドウを書き換え** を有効にします。既定ではオフで、オフにするとネイティブ Console ウィンドウに戻ります。

![Console ウィンドウ：ツールバー、ログ項目、詳細パネル](/ui-toolkit-patches/console-window.png)

## ツールバー

- **Clear** とドロップダウン（**Clear on Play**、**Clear on Build**、**Clear on Recompile**）。
- 重複ログをまとめる **Collapse**、エラー時に再生モードを一時停止する **Error Pause**。
- Editor／接続中プレイヤーのドロップダウンと **Settings** メニュー。
- フィールド内クリアボタン付きの**検索**フィールド。
- クリック可能な**情報**、**警告**、**エラー**カウンター。対応するログフィルターを切り替えます。

## ログ一覧

各ログブロックは重要度アイコンと、設定された単一行メッセージ・スタック行数（既定 4 行、環境設定で 1–10）を表示します。**Collapse** 有効時は重複項目に件数バブルを表示します。並び順は最新発生時刻順で、同じログが再発生するとブロックが最下部へ移動して時刻が更新されます。

一覧が最下部にある場合は新しいログに追従し、上へスクロールしている場合は位置を維持します。ブロックをシングルクリックすると選択され、オブジェクトコンテキストがある場合はそのオブジェクトを選択・ピン表示します。ダブルクリックでソースファイルを開きます。選択ブロックはハイライトされます。

## 詳細パネル

サイズ変更可能な下部の詳細パネルは選択ログ全体を表示し、折り返し、テキスト選択／コピー、記録ファイルと行を開くクリック可能なファイルパスリンクに対応します。ツールバーには **Copy Log** と **Open Source** があり、コピー後は短時間フィードバックを表示します。リンクは詳細パネルのみに表示され、一覧行には出ません。

ログブロックを右クリックすると **Copy Log**、**Copy Message**（タイムスタンプとスタックなし）、**Open Source**、**Select Context Object** を選べます。空の一覧領域を右クリックすると **Copy Visible Logs** または Console をクリアできます。

## キーボードとスタックモード

| キー | 操作 |
| --- | --- |
| `Ctrl+F` | 検索フィールドへフォーカス |
| `Escape` | 検索をクリア（または現在のポップアップを閉じる） |
| `Up`／`Down` | ブロック選択時に選択ログを移動 |
| `Enter` | 選択ログのソースファイルを開く |
| `Ctrl+C` | 選択ログをコピー |

**Strip logging callstack** には 3 つのモードがあります。

- **None**：スタックを変更しません。
- **Strip logging callstack**：`HideInCallstack` または `StackTraceHidden` が付いたメソッドのフレームを削除し、Unity 相当の除去を両属性へ拡張します。
- **Move hidden frames to end**（既定）：フレームを残しつつ可視コールスタックの後ろへ移動し、実際の呼び出し位置を先頭に保ちます。

## オプションと環境設定

[環境設定](./Preferences.md)の Console セクションはウィンドウ内 Settings メニューと同じ項目を提供します：**Sync with Unity Console Settings**、**Collapse**、**Show Timestamp**、スタックモード、**Use Monospace font**、**Log Entry Lines**（1–10）、**Log Font Size**（8–24、既定 11）、**Clear on Play／Build／Recompile**、**Error Pause**、ネイティブ Stack Trace Logging サブメニュー。

**Clear on Play**、**Clear on Build**、**Clear on Recompile**、**Error Pause** は常に Unity ネイティブ Console 設定を読み書きします。**Sync with Unity Console Settings** がオンの場合、残りの Console オプションも Unity ネイティブフラグと `ConsoleWindowLogLineCount` に追従・編集します。オフの場合は本パッケージ独自の値を使用します。スタック除去モードとログフォントサイズは Unity 設定から独立しています。

[環境設定](./Preferences.md)で **Console ウィンドウを書き換え** をオフにするとネイティブ Console ウィンドウに戻ります。
