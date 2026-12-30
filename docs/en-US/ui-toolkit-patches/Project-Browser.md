# Project Browser

The Project Browser replaces the Project window's IMGUI content with a UI Toolkit view while keeping the native Project window as its host. Toolbar extensions, focus handling and `projectWindowItemOnGUI` callbacks keep working.

Enable **Rewrite Project Browser (Trial)** in [Preferences](./Preferences.md). It is off by default; turning it off restores the native Project window.

![Project Browser with folder tree, asset list, markers and badges](/ui-toolkit-patches/project-browser.png)

## Layout and toolbar

- **Folder tree** on the left with Favorites, Tags, Assets and Packages sections.
- **Breadcrumb bar** with clickable folder segments and arrow menus for subfolders.
- **Asset list or grid** on the right, with the selected path in the bottom bar and an icon-size slider.
- **Create** (`+`) button with its dropdown, **Back**/**Forward** history buttons (`Ctrl+[` / `Ctrl+]`), **Favorite** toggle, **Asset Marker** palette and **Tags** button.
- **Search** field, clear button and advanced Search window button. Search scopes: **All**, **In Packages**, **In Assets** and **Selected Folder**; type, label and import-log filters can be combined, and a search can be saved.
- **Hidden packages** visibility toggle with the hidden package count. The state and the folder tree width are stored per project.

## Folder tree and search

Favorites read Unity's native saved-search tree (All Materials, All Models, All Prefabs, custom saved searches) and project bookmarks added from the native `Assets/Add to Favorites` menu. Packages appear under their display names. Expanded folders and favorites are remembered per project.

Folder and subasset guide lines are drawn by UI Toolkit. Branches without a foldout arrow extend to the icon; rows with an arrow leave room for it. Folder icons can show a small overlay of the dominant content type inside the folder.

Search uses `AssetDatabase.FindAssets`; clicking a folder while searching exits search and opens that folder. Results keep the full asset location in their rows.

## Asset list and grid

- **List / tree mode** (leftmost slider position, 16 px): UI Toolkit `TreeView` with native foldout arrows for collapsible subassets and natural base-name sorting.
- **Icon grid** (drag the slider right, up to 64 px): asynchronous `AssetPreview` thumbnails for models, materials and other assets.
- Browsing and search results keep independent icon sizes (defaults: 16 px list for browsing, 32 px grid for search).
- **Ctrl + mouse wheel** adjusts the active icon size in 4 px steps and updates the slider and saved size.
- Bottom bar shows the selected path, item icon and the size slider.

## Markers, tags and appearance

- **Asset Markers** tint list rows and grid icons with a per-project color. The toolbar marker palette opens preset swatches and a custom color square opening Unity's Color Picker; **Apply** sets markers for the selected assets/folders and **Remove Marker** clears them.
- **Project Tags** create named tags with a color picker/hex value, assign or remove them on selected assets/folders, and delete them. Tags appear as colored badges on asset rows and in a **Tags** section of the folder tree; selecting a tag filters the right pane to its assets.
- **Prefab Info Badges** show regular/variant type and parent; **Material Variant**, **Render Queue** (`Q: ...`) and **Shader** badges appear on material rows.
- **Folder Content Overlay**, **Custom Icon Overlays** (reads lilEditorToolbox Icon Overlay data when installed), **Alternating Row Backgrounds**, **Folder & Subasset Hierarchy Lines**, **Unitypackage Import Highlight** and **Show File Suffix** can be toggled in [Preferences](./Preferences.md).
- When [lilEditorToolbox](https://github.com/lilxyzw/lilEditorToolbox) is installed, its Unitypackage selector appears as a UI Toolkit toolbar button with the same icon, import history and popup behavior; it is not shown when lilEditorToolbox is not installed.
- When lilEditorToolbox is installed, its own Project Extension IMGUI drawing and asset-marker/unitypackage toolbar buttons are hidden while the rewrite is active to avoid duplicate drawing, while custom project extension callbacks keep working.

## Actions and shortcuts

| Action | How |
| --- | --- |
| Open selected item | Double-click or `Enter` |
| Rename inline | `F2` or `Assets > Rename` context menu |
| Delete | `Delete` (routed through YKYToolkit's delete dialog when installed) |
| Duplicate / Cut / Copy / Paste | `Ctrl+D` / `Ctrl+X` / `Ctrl+C` / `Ctrl+V` |
| Select all visible | `Ctrl+A` |
| Clear selection | `Shift+D` or click blank space |
| Navigate back / forward | `Ctrl+[` / `Ctrl+]` |
| Go to parent folder | `Backspace` |
| Move selection | Arrow keys (grid uses spatial movement) |
| Move selection from search | `Up` / `Down` in the search field |
| Focus / clear search | `Ctrl+F` / `Escape` |
| Refresh assets | `Ctrl+R` |
| Resize icons | `Ctrl` + mouse wheel or bottom slider |
| Context menu | Right-click a row, folder tree row or blank area |

Assets and folders can be dragged onto folder tree rows, list rows or breadcrumb segments to move them with `AssetDatabase.MoveAsset`. Drags also start a native `DragAndDrop` operation for tools such as Editor Patcher's Object Shelf. Files dropped from the OS are copied into the target `Assets` folder; name collisions get a numbered suffix and `.unitypackage` files open the package importer.

The native `Assets` context menu is queued until after a repaint so the clicked row highlights under the menu. Extension callbacks (`EditorApplication.projectWindowItemOnGUI` and `projectWindowItemInstanceOnGUI`) are still invoked through an `IMGUIContainer` overlay with matching indentation rects, including subassets.

## Fallback

Turning off **Rewrite Project Browser (Trial)** in [Preferences](./Preferences.md) returns the native Project window. Other Project Browser appearance options in Preferences remain stored for when the rewrite is enabled again.
