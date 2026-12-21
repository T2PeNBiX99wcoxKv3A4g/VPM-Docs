# インストール

VRCFury Disabler は VPM パッケージ `io.github.ykysnk.vrcfury-disabler` です。VPM リポジトリ一覧 <https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/> で配布されており、ソースとリリースは [GitHub](https://github.com/T2PeNBiX99wcoxKv3A4g/VPM.VRCFuryDisabler) にあります。

## VPM クライアントでインストールする

1. ALCOM の VPM リポジトリ設定（**Add Repository**）または VPM CLI で、リポジトリ一覧 `https://t2penbix99wcoxkv3a4g.github.io/VPM.VRCFuryDisabler/index.json` を追加します。
2. パッケージ一覧から **VRCFury Disabler**（`io.github.ykysnk.vrcfury-disabler`）を Unity プロジェクトにインストールします。
3. VPM に依存関係を解決させます。依存パッケージは本パッケージと一緒にインストールされます。

## 要件

- **Unity 2022.3** 以降（`package.json` の `"unity": "2022.3"`）。
- **VRCFury**（`com.vrcfury.vrcfury`）**1.1384.0 以降**。すべてのパッチ対象は完全な型名とメソッド名でリフレクション解決され、VRCFury のアセンブリをコンパイル時に参照することはありません。VRCFury の更新で対象が変わった場合、見つからない対象はユーティリティのパッチフレームワークによって警告としてログ出力され、そのスイッチは効果を持たなくなります。
- **エディター専用**: アセンブリはエディター用にのみコンパイルされ（`includePlatforms: ["Editor"]`）、アバターやワールドにランタイムコンポーネントやアセットを追加しません。
- **VRChat SDK パッケージは任意**です。エディターアセンブリは `com.vrchat.base`（`VRCF_DISABLER_BASE`）、`com.vrchat.avatars`（`VRCF_DISABLER_AVATARS`）、`com.vrchat.worlds`（`VRCF_DISABLER_WORLDS`）のバージョン定義を宣言しており、アバターとワールドの進捗ウィンドウパッチは対応する SDK パッケージがある場合にのみコンパイルされます。その他のスイッチはこれらの SDK パッケージなしでも動作します。

## 依存関係

3 つの依存関係はすべて `package.json` に VPM 依存として宣言されており、パッケージと一緒に自動でインストールされます:

| パッケージ | 最低バージョン | 用途 |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | パッチローダーで使う `PatchLoader`、`Patch<T>` / `PatchMethod<T>`、リフレクションヘルパー、`ExportsPatchLoader`、ログ。 |
| `io.github.ykysnk.localization` | `1.1.0` | ローカライズされたウィンドウと Preferences の文言、ヘッダーの言語ピッカー、`UpdateHelper` によるライブテキストバインド。 |
| `com.vrcfury.vrcfury` | `1.1384.0` | パッチ対象のパッケージ。クラスとメソッドは実行時に完全名で参照されます。 |

パッチローダーは `[assembly: ExportsPatchLoader(typeof(Loader))]` でエクスポートされ、Harmony ID は `io.github.ykysnk.vrcfury-disabler.patches` です。

## 設定の保存場所

すべてのスイッチは、Unity の `EditorPrefs` にキー接頭辞 `io.github.ykysnk.vrcfury-disabler.` とトグル ID を続けたキーで、ユーザーごとの真偽値として保存されます（例: `io.github.ykysnk.vrcfury-disabler.progress-window-rewrite`）。すべてのキーの既定値は `false`（オフ）です。

- `EditorPrefs` は同じユーザーとエディター環境で開いたすべての Unity プロジェクト間で共有されます。プロジェクト内には保存されず、バージョン管理にもコミットされません。
- 単独ウィンドウと Preferences ページは同じキーを読み書きするため、常に同じ値を表示します。一方のビューでスイッチを変更すると、もう一方のビューも即座に更新されます。
- 選択した UI 言語は `io.github.ykysnk.localization` がパッケージ ID `io.github.ykysnk.vrcfury-disabler` に対して保存します。
- パッケージをアンインストールしても `EditorPrefs` のキーは削除されません。きれいな状態にしたい場合は、アンインストール前にスイッチをオフにする（または各カードの **すべて解除** ボタンを使う）とよいでしょう。

## インストール後

- **Tools &gt; VRCFury Disabler** または **Edit &gt; Preferences &gt; VRCFury Disabler**（macOS では **Unity &gt; Preferences &gt; VRCFury Disabler**）を開きます。
- すべてのスイッチはオフの状態で始まるため、スイッチを有効にするまでパッケージをインストールしても動作は変わりません。
- 上部の免責事項、カード、**すべて選択** / **すべて解除** ボタン、リロードバナーについては [インターフェース](./Interface.md) と [リロード](./Reloading.md) で説明しています。

## アップデート

パッケージは通常どおり VPM クライアントから更新します。パッチ対象は実行時に完全な型名とメソッド名で解決されるため、VRCFury の更新で対象の名前が変わったり削除されたりしてもコンパイルは壊れません。該当するパッチは対象が見つからない警告をログ出力し、VRCFury Disabler が更新されるまで無効のままになります。スイッチを有効にした状態で問題を報告したい場合は、まずすべての機能を無効にしてください。免責事項は [概要](./Overview.md) を参照してください。
