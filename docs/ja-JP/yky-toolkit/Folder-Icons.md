# フォルダアイコン

YKY Toolkit は Unity 標準のフォルダアイコンを置き換えずに、プロジェクトウィンドウのフォルダへカスタムアイコンを割り当てます。アイコンはフォルダ自身の内部に保存されるので、フォルダと一緒に移動し、ツールキットがインストールされたプロジェクトを開く誰でも使えます。

## アイコンの割り当て

- フォルダを右クリックして **Assets &gt; YKYToolkit &gt; Edit Folder Icon...** を選びます。
- **Tools &gt; YKYToolkit &gt; Folder Icon** でも同じウィンドウが開きます。
- プロジェクト内の任意の `Texture2D` を選ぶか、**外部画像をインポート...** を押して PNG、JPG/JPEG、TGA、BMP、PSD をプロジェクト外から選びます。
- **適用** を押します。画像は `FolderIcon.<ext>` としてフォルダ内へコピーされ、その隣に `FolderIcon.asset`（`FolderIconData`）が作成されて、コピーされたテクスチャをアセットの GUID で参照します。
- **解除** は `FolderIcon.asset` とコピーされた `FolderIcon` テクスチャを削除します。

![フォルダアイコンウィンドウ](/yky-toolkit/folder-icon-window.png)

外部画像は選択したフォルダへ `FolderIcon.<ext>` として直接コピーされ、すぐに適用されます。

## FolderIcon.asset インスペクター

`FolderIcon.asset` を選択すると、フォルダパス、アイコンのプレビュー、状態、**アイコン** フィールド、**外部画像をインポート...**、**解除**、**フォルダーアイコンウィンドウを開く** を備えたカスタムインスペクターが表示されます。

![FolderIcon.asset インスペクター](/yky-toolkit/folder-icon-inspector.png)

インスペクターで別のアイコンを選ぶと、選択したテクスチャがフォルダへコピーされ、シリアライズされた参照が更新されます。解除すると、アイコンコンテナとコピーされたテクスチャが削除されます。

## 保存形式

```
<Folder>/
  FolderIcon.png      (or .jpg, .jpeg, .tga, .bmp, .psd)
  FolderIcon.asset    (FolderIconData pointing at the texture)
```

使われるのはこの 2 ファイルだけで、グローバルな設定ファイルはありません。Unity にはフォルダアイコンの公開 API がないため、プロジェクトウィンドウはツールキットのエディタコードを通じて描画します。アイコンを表示するにはツールキットがインストールされている必要があります。
