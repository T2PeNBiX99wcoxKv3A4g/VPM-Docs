# 貼圖容器

兩種 ScriptedImporter 資產會產生 `Texture2D` 主物件，讓資產可以直接指定到材質的貼圖欄位：

- **Texture Container**（`.ykytexcontainer`）會把一疊圖層合併成一張貼圖。
- **Mask Texture Container**（`.ykymaskcontainer`）會把最多四張遮罩貼圖打包到 R、G、B 與 A 色版。

可從 **Assets &gt; Create &gt; YKYToolkit &gt; Texture Container** 或 **Mask Texture Container** 建立兩者之一。編輯內容會保留在草稿中，只有按下 **Apply** 時才會儲存並重新匯入。

## Texture Container 檢視器

圖層清單依合成順序存放來源 `Texture2D` 資產。第一個啟用的圖層決定輸出尺寸；後續圖層會合成在上方。

- 把 `Texture2D` 資產拖曳到清單上（或使用 `+`）以加入圖層；拖曳到圖層的貼圖欄位即可取代該圖層的貼圖。
- 拖曳控制點可重新排列圖層；使用頁尾按鈕可加入、移除或清除所有圖層。
- 在圖層上按右鍵可使用 **Move Up**、**Move Down**、**Duplicate** 與 **Delete**。
- 每個圖層都有啟用、貼圖、色調、**Use Alpha**、不透明度、混合模式（Normal、Multiply、Add、Screen、Overlay、Darken、Lighten、Difference、Subtract）、HSV/Gamma 與個別圖層重設。

![Texture Container 檢視器](/yky-toolkit/texture-container-inspector.png)

### 貼圖選項

**Texture Options** 卡片涵蓋支援的 TextureImporter 風格設定：

- **Texture Type**、**Texture Shape**、**sRGB**、**Alpha Source** 與 **Alpha Is Transparency**。
- **Advanced**：Non-Power of 2、Read/Write、Virtual Texture Only、Generate Mipmaps、Use Mipmap Limits、Mipmap Limit Group、Mip Streaming、Priority、Mipmap Filtering (Box/Kaiser)、Preserve Coverage/Alpha Cutoff、Replicate Border、Fadeout to Gray、Ignore PNG Gamma、Swizzle、Wrap Mode、Filter Mode 與 Aniso Level。

![貼圖選項與進階設定](/yky-toolkit/texture-container-options.png)

### 平台設定

**Platform Settings** 卡片有 **Default**、**Standalone**、**Android** 與 **iOS** 分頁。平台分頁有覆寫開關，可設定 Max Size、Resize Algorithm、Format 與 Compressor Quality。Default 則有共用的 Max Size、Resize Algorithm、Format、Compression、Use Crunch Compression，以及（在適用時）Compressor Quality。格式包含 Automatic、DXT1、DXT5、BC7、ASTC 4x4/6x6/8x8、ETC2、RGBA 32 bit 與 RGB 24 bit。匯入時會套用目前建置目標的覆寫。

![平台設定](/yky-toolkit/texture-container-platforms.png)

壓縮控制項會隨著選取的 Format 切換：Automatic 顯示 Compression 預設與 crunch 選項；明確的壓縮格式顯示 Compressor Quality；未壓縮格式則全部隱藏。

### 套用與還原

變更永遠不會自動套用。**Apply** 會儲存 JSON 並重新匯入產生的貼圖；**Revert** 會重新載入最後一次套用的狀態。帶著未儲存的變更離開檢視器時會開啟儲存／取消對話框。先前產生在根層級的舊 JSON 選項欄位會自動遷移。

## Mask Texture Container 檢視器

遮罩容器會把四張選用來源貼圖的亮度打包到 R、G、B 與 A。每個色版都有一個 `Texture2D` 欄位與 **invert** 開關；空白色版輸出 `0`。**Clear** 會清空全部四個色版。

![Mask Texture Container 檢視器](/yky-toolkit/texture-mask-inspector.png)

遮罩檢視器與圖層容器共用相同的 Texture Options、Platform Settings、Apply 與 Revert 行為。
