# 文件夹图标

YKY Toolkit 可以为文件夹指定自定义的 Project 窗口图标，而不会替换 Unity 自带的文件夹图标。图标存储在文件夹自身内部，因此会随文件夹一起移动，任何安装了工具包并打开该项目的人都能看到它。

## 指定图标

- 右键点击文件夹，选择 **Assets &gt; YKYToolkit &gt; Edit Folder Icon...**。
- **Tools &gt; YKYToolkit &gt; Folder Icon** 会打开同一个窗口。
- 选择项目中的任意 `Texture2D`，或按下 **导入外部图片...** 从项目外部选择 PNG、JPG/JPEG、TGA、BMP 或 PSD。
- 按下 **应用**。图片会被复制到文件夹中并命名为 `FolderIcon.<ext>`，同时在旁边创建 `FolderIcon.asset`（`FolderIconData`），通过资源的 GUID 引用复制过来的贴图。
- **清除** 会移除 `FolderIcon.asset` 和复制过来的 `FolderIcon` 贴图。

![文件夹图标窗口](/yky-toolkit/folder-icon-window.png)

外部图片会直接复制到所选文件夹中并命名为 `FolderIcon.<ext>`，然后立即应用。

## FolderIcon.asset 检视器

选中 `FolderIcon.asset` 会显示自定义检视器，其中包含文件夹路径、图标预览、状态、**图标** 字段、**导入外部图片...**、**清除** 以及 **打开文件夹图标窗口**。

![FolderIcon.asset 检视器](/yky-toolkit/folder-icon-inspector.png)

在检视器中选择其他图标会把所选贴图复制到文件夹中并更新序列化引用。清除会移除图标容器及其复制过来的贴图。

## 存储格式

```
<Folder>/
  FolderIcon.png      （或 .jpg、.jpeg、.tga、.bmp、.psd）
  FolderIcon.asset    （指向该贴图的 FolderIconData）
```

只使用这两个文件；不存在全局设置文件。Unity 没有用于文件夹图标的公共 API，因此 Project 窗口通过工具包的编辑器代码来绘制它们，必须安装工具包图标才会显示。
