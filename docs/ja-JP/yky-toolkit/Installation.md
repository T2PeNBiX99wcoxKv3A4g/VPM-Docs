# インストール

`io.github.ykysnk.yky-toolkit` を ALCOM、VPM CLI、またはリポジトリをプロジェクトに追加して導入します。パッケージは
`io.github.ykysnk.utils` と `io.github.ykysnk.localization` に依存しており、VPM が一緒にインストールします。

## インストール後

ウィンドウは **Tools &gt; YKYToolkit** に表示されます:

- UPM Installer
- Package Security Rules
- Import Watcher と Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Performance Diagnostics
- Script Browser
- Avatar Batch Uploader（VRChat Avatars SDK が必要）
- Folder Icon
- Preferences
- Clear Shader Cache、Force Clear Temp Files、Clear Empty Folder、Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

また、`.unitypackage` をインポートすると、Unity の Import Unity Package ダイアログの代わりにツールキットの
[パッケージインポートウィンドウ](./Package-Import.md) が開きます。プレビューと、[パッケージセキュリティルール](./Package-Security-Rules.md)
による静的セキュリティチェックを備えています。[環境設定](./Preferences.md) で **YKY Toolkit のパッケージインポートウィンドウを使用**
をオフにすると Unity のダイアログに戻ります。

コンテキスト操作は **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit**、およびコンポーネントメニューに追加されます。また **Assets &gt; Create &gt; YKYToolkit** は Texture Container と Mask Texture Container アセットを追加します。[フォルダアイコン](./Folder-Icons.md)、[テクスチャコンテナ](./Texture-Containers.md)、[Animator パラメーターカーブ](./Animator-Parameter-Curves.md) を参照してください。

[アバター一括アップローダー](./Avatar-Batch-Uploader.md) は VRChat Avatars SDK（`com.vrchat.avatars`）がインストールされている場合にのみ表示されます。ツールキットはこれに依存しておらず、なくても動作します。

## 任意: lilEditorToolbox

`jp.lilxyzw.editortoolbox` は任意です。ツールキットの [パッケージインポートウィンドウ](./Package-Import.md)、VRChat
コンポーネントアイコン、[コンポーネントアイコン](./Preferences.md) のマッピングはすべてなしでも動作します。パッケージ
インポートの置き換えは [環境設定](./Preferences.md) で切り替えられます。
