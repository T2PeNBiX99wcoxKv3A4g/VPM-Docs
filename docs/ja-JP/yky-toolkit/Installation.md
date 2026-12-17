# インストール

`io.github.ykysnk.yky-toolkit` を ALCOM、VPM CLI、またはリポジトリをプロジェクトに追加して導入します。パッケージは
`io.github.ykysnk.utils` と `io.github.ykysnk.localization` に依存しており、VPM が一緒にインストールします。

## インストール後

ウィンドウは **Tools &gt; YKYToolkit** に表示されます:

- UPM Installer
- Import Watcher と Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Folder Icon
- Preferences
- Clear Shader Cache、Force Clear Temp Files、Clear Empty Folder、Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

コンテキスト操作は **GameObject &gt; YKYToolkit**、**Assets &gt; YKYToolkit**、およびコンポーネントメニューに追加されます。また **Assets &gt; Create &gt; YKYToolkit** は Texture Container と Mask Texture Container アセットを追加します。[フォルダアイコン](./Folder-Icons.md)、[テクスチャコンテナ](./Texture-Containers.md)、[Animator パラメーターカーブ](./Animator-Parameter-Curves.md) を参照してください。

## 任意: lilEditorToolbox

`jp.lilxyzw.editortoolbox` がインストールされている場合、ツールキットは `.unitypackage` ファイルをそれ経由でインポートし、環境設定の一般トグルで Inspector のコンポーネントアイコンを同梱の CC0 VRChat アイコンに置き換えられます。ない場合は Unity 標準のインポーターにフォールバックし、そのトグルは表示されませんが、コンポーネントアイコンのマッピングリストは引き続き動作します。
