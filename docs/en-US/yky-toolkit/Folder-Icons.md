# Folder Icons

YKY Toolkit assigns custom Project-window icons to folders without replacing Unity's built-in folder icon. The icon is stored inside the folder itself, so it travels with the folder and is available to anyone who opens the project with the toolkit installed.

## Assigning an icon

- Right-click a folder and choose **Assets &gt; YKYToolkit &gt; Edit Folder Icon...**.
- **Tools &gt; YKYToolkit &gt; Folder Icon** opens the same window.
- Pick any `Texture2D` in the project, or press **Import External Image...** to choose a PNG, JPG/JPEG, TGA, BMP or PSD from outside the project.
- Press **Apply**. The image is copied into the folder as `FolderIcon.<ext>` and a `FolderIcon.asset` (`FolderIconData`) is created next to it, referencing the copied texture by its asset GUID.
- **Clear** removes `FolderIcon.asset` and the copied `FolderIcon` texture.

![Folder Icon window](/yky-toolkit/folder-icon-window.png)

An external image is copied directly into the selected folder as `FolderIcon.<ext>` and applied immediately.

## FolderIcon.asset Inspector

Selecting `FolderIcon.asset` shows a custom Inspector with the folder path, icon preview, status, an **Icon** field, **Import External Image...**, **Clear** and **Open Folder Icon Window**.

![FolderIcon.asset Inspector](/yky-toolkit/folder-icon-inspector.png)

Choosing a different icon in the Inspector copies the selected texture into the folder and updates the serialized reference. Clearing removes the icon container and its copied texture.

## Storage format

```
<Folder>/
  FolderIcon.png      (or .jpg, .jpeg, .tga, .bmp, .psd)
  FolderIcon.asset    (FolderIconData pointing at the texture)
```

Only these two files are used; there is no global settings file. Unity has no public API for folder icons, so the Project window draws them through the toolkit's editor code and the toolkit must be installed for the icon to appear.
