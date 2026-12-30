# Project 浏览器

Project 浏览器使用 UI Toolkit 视图替换 Project 窗口的 IMGUI 内容，同时保留原生 Project 窗口作为宿主。工具栏扩展、焦点处理和 `projectWindowItemOnGUI` 回调仍可工作。

在[首选项](./Preferences.md)中启用 **重写 Project 浏览器（试验）**。此项默认关闭；关闭后恢复原生 Project 窗口。

![Project 浏览器：文件夹树、资源列表、标记与标签](/ui-toolkit-patches/project-browser.png)

## 布局与工具栏

- 左侧**文件夹树**包含 Favorites、Tags、Assets 与 Packages 区域。
- **路径栏**可点击文件夹段，并通过箭头菜单列出子文件夹。
- 右侧为**资源列表或网格**，底部栏显示选中路径和图标大小滑块。
- **Create**（`+`）按钮及其下拉菜单、**Back**／**Forward** 历史按钮（`Ctrl+[`／`Ctrl+]`）、**Favorite** 切换、**Asset Marker** 调色板与 **Tags** 按钮。
- **搜索**字段、清除按钮和高级 Search 窗口按钮。搜索范围包括 **All**、**In Packages**、**In Assets** 和 **Selected Folder**；可组合类型、标签和导入日志筛选，并可保存搜索。
- **隐藏包**显示切换和隐藏包计数。状态与文件夹树宽度按项目保存。

## 文件夹树与搜索

Favorites 读取 Unity 原生保存搜索树（All Materials、All Models、All Prefabs、自定义保存搜索），以及从原生 `Assets/Add to Favorites` 菜单添加的项目书签。包按显示名称列出。展开的文件夹与 Favorites 按项目记住。

文件夹和子资源层级线由 UI Toolkit 绘制。没有展开箭头的行会让连接线延伸到图标；有箭头的行则保留箭头空间。文件夹图标可叠加显示文件夹内主要文件类型的小图标。

搜索使用 `AssetDatabase.FindAssets`；搜索时点击文件夹会退出搜索并打开该文件夹。结果行会保留完整资源位置。

## 资源列表与网格

- **列表／树形模式**（滑块最左，16 px）：UI Toolkit `TreeView`，支持可折叠子资源的原生展开箭头和自然文件名排序。
- **图标网格**（将滑块向右拖至最大 64 px）：模型、材质等资源以异步 `AssetPreview` 缩略图显示。
- 浏览和搜索结果各自保留图标大小（默认为浏览列表 16 px、搜索网格 32 px）。
- **Ctrl + 鼠标滚轮**以 4 px 步进调整当前图标大小，并更新滑块和保存值。
- 底部栏显示选中路径、项目图标和大小滑块。

## 标记、标签与外观

- **Asset Markers** 按项目保存颜色，为列表行和网格图标着色。工具栏标记调色板提供预设色块和可打开 Unity Color Picker 的自定义颜色方块；**Apply** 应用于选中资源／文件夹，**Remove Marker** 清除标记。
- **Project Tags** 可创建带名称和颜色（颜色选择器／十六进制值）的标签，在选中资源／文件夹上添加或移除标签，以及删除标签。标签显示在资源行的彩色徽章上，也列在文件夹树的 **Tags** 区域；选择标签会将右侧筛选为其资源。
- **Prefab Info Badges** 显示普通／变体类型与父对象；材质行显示 **Material Variant**、**Render Queue**（`Q: ...`）与 **Shader** 徽章。
- **Folder Content Overlay**、**Custom Icon Overlays**（安装 lilEditorToolbox 时读取其 Icon Overlay 数据）、**Alternating Row Backgrounds**、**Folder & Subasset Hierarchy Lines**、**Unitypackage Import Highlight** 与 **Show File Suffix** 可在[首选项](./Preferences.md)切换。
- 安装 [lilEditorToolbox](https://github.com/lilxyzw/lilEditorToolbox) 时，其 Unitypackage 选择器会以相同图标、导入历史与弹出菜单行为的 UI Toolkit 工具栏按钮显示；未安装 lilEditorToolbox 时不会显示该按钮。
- 安装 lilEditorToolbox 时，重写启用期间会隐藏其自身的 Project Extension IMGUI 绘制与 asset-marker／unitypackage 工具栏按钮以避免重复绘制；自定义项目扩展回调仍会工作。

## 操作与快捷键

| 操作 | 方式 |
| --- | --- |
| 打开选中项目 | 双击或 `Enter` |
| 就地重命名 | `F2` 或 `Assets > Rename` 上下文菜单 |
| 删除 | `Delete`（安装 YKYToolkit 时先交由它的删除对话框处理） |
| 复制／剪切／粘贴 | `Ctrl+D`／`Ctrl+X`／`Ctrl+C`／`Ctrl+V` |
| 全选当前可见项目 | `Ctrl+A` |
| 取消选择 | `Shift+D` 或点击空白区域 |
| 后退／前进 | `Ctrl+[`／`Ctrl+]` |
| 前往上一层文件夹 | `Backspace` |
| 移动选择 | 方向键（网格按画面位置移动） |
| 从搜索结果移动选择 | 搜索字段中按 `Up`／`Down` |
| 聚焦／清除搜索 | `Ctrl+F`／`Escape` |
| 刷新资源 | `Ctrl+R` |
| 调整图标大小 | `Ctrl` + 鼠标滚轮或底部滑块 |
| 上下文菜单 | 右键点击行、文件夹树行或空白区域 |

资源与文件夹可拖到文件夹树行、列表行或路径栏段，并通过 `AssetDatabase.MoveAsset` 移动。拖拽也会启动原生 `DragAndDrop` 操作，供 Editor Patcher 的 Object Shelf 等工具使用。从操作系统拖入的文件会复制到目标 `Assets` 文件夹；名称冲突时自动添加数字后缀，`.unitypackage` 文件则打开包导入器。

原生 `Assets` 上下文菜单会等到重绘后才打开，让被点击的行先在菜单下方高亮。扩展回调（`EditorApplication.projectWindowItemOnGUI` 与 `projectWindowItemInstanceOnGUI`）仍通过匹配缩进矩形的 `IMGUIContainer` 叠加层调用，包括子资源。

## 回退

在[首选项](./Preferences.md)关闭 **重写 Project 浏览器（试验）** 会恢复原生 Project 窗口。其他 Project 浏览器外观选项仍会保存，待重新启用时应用。
