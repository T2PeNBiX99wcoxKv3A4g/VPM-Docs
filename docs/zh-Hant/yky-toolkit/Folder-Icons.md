# 資料夾圖示

YKY Toolkit 可以在不取代 Unity 內建資料夾圖示的情況下，為資料夾指定自訂的 Project 視窗圖示。圖示儲存在資料夾本身內部，因此會跟著資料夾一起移動，任何安裝了工具組並開啟專案的人都能看到。

## 指派圖示

- 在資料夾上按右鍵，選擇 **Assets &gt; YKYToolkit &gt; Edit Folder Icon...**。
- **Tools &gt; YKYToolkit &gt; Folder Icon** 會開啟同一個視窗。
- 選擇專案中的任何 `Texture2D`，或按下 **Import External Image...** 從專案外選擇 PNG、JPG/JPEG、TGA、BMP 或 PSD。
- 按下 **Apply**。圖片會以 `FolderIcon.<ext>` 複製到資料夾中，並在旁邊建立一個以資產 GUID 參照複製貼圖的 `FolderIcon.asset`（`FolderIconData`）。
- **Clear** 會移除 `FolderIcon.asset` 與複製的 `FolderIcon` 貼圖。

![Folder Icon 視窗](/yky-toolkit/folder-icon-window.png)

外部圖片會直接以 `FolderIcon.<ext>` 複製到選取的資料夾並立即套用。

## FolderIcon.asset 檢視器

選取 `FolderIcon.asset` 時會顯示自訂檢視器，包含資料夾路徑、圖示預覽、狀態、**Icon** 欄位、**Import External Image...**、**Clear** 與 **Open Folder Icon Window**。

![FolderIcon.asset 檢視器](/yky-toolkit/folder-icon-inspector.png)

在檢視器中選擇不同的圖示時，會把選取的貼圖複製到資料夾並更新序列化的參照。清除則會移除圖示容器與其複製的貼圖。

## 儲存格式

```
<Folder>/
  FolderIcon.png      (or .jpg, .jpeg, .tga, .bmp, .psd)
  FolderIcon.asset    (FolderIconData pointing at the texture)
```

只會使用這兩個檔案；沒有全域設定檔。Unity 沒有資料夾圖示的公開 API，因此 Project 視窗會透過工具組的編輯器程式碼繪製圖示，必須安裝工具組圖示才會出現。
