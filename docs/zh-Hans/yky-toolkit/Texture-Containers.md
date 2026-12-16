# 贴图容器

两个 ScriptedImporter 资源会生成一个 `Texture2D` 主对象，使该资源可以直接指定到材质的贴图槽位：

- **Texture Container**（`.ykytexcontainer`）把一叠图层合并为一张贴图。
- **Mask Texture Container**（`.ykymaskcontainer`）把最多四张贴图遮罩打包到 R、G、B 和 A 通道中。

可以通过 **Assets &gt; Create &gt; YKYToolkit &gt; Texture Container** 或 **Mask Texture Container** 创建它们。编辑内容会保存在草稿中，只有按下 **应用** 时才会保存并重新导入。

## 贴图容器检视器

图层列表按合成顺序保存源 `Texture2D` 资源。第一个启用的图层决定输出尺寸；后续图层叠加在它上方。

- 把 `Texture2D` 资源拖到列表上（或使用 `+`）来添加图层；拖到某个图层的贴图字段上可替换该图层的贴图。
- 拖动句柄可以重新排列图层；使用底部按钮可以添加、删除或清空所有图层。
- 右键点击图层可选择 **上移**、**下移**、**复制** 和 **删除**。
- 每个图层都有启用、贴图、着色、**使用 Alpha**、不透明度、混合模式（Normal、Multiply、Add、Screen、Overlay、Darken、Lighten、Difference、Subtract）、HSV / Gamma 以及单图层重置。

![贴图容器检视器](/yky-toolkit/texture-container-inspector.png)

### 贴图选项

**贴图选项** 卡片涵盖受支持的 TextureImporter 风格设置：

- **纹理类型**、**纹理形状**、**sRGB（颜色贴图）**、**Alpha 来源** 和 **Alpha 为透明**。
- **高级**：非 2 的幂、读/写、仅虚拟纹理、生成 Mipmap、使用 Mipmap 限制、Mipmap 限制组、Mip 流式加载、优先级、Mipmap 过滤（Box/Kaiser）、保留覆盖率/Alpha 阈值、复制边缘、渐隐为灰色、忽略 PNG Gamma、通道重排、环绕模式、过滤模式和各向异性等级。

![贴图选项与高级设置](/yky-toolkit/texture-container-options.png)

### 平台设置

**平台设置** 卡片包含 **默认**、**独立平台**、**Android** 和 **iOS** 选项卡。平台选项卡带有覆盖开关，可以设置最大尺寸、缩放算法、格式和压缩质量。默认选项卡包含共享的最大尺寸、缩放算法、格式、压缩、使用 Crunch 压缩，以及（在适用时）压缩质量。格式包括自动、DXT1、DXT5、BC7、ASTC 4x4/6x6/8x8、ETC2、RGBA 32 位和 RGB 24 位。当前构建目标的覆盖会在导入时应用。

![平台设置](/yky-toolkit/texture-container-platforms.png)

压缩控件会随所选格式变化：自动会显示压缩预设和 Crunch 选项；显式的压缩格式会显示压缩质量；未压缩格式则会隐藏这些选项。

### 应用与还原

更改永远不会自动应用。**应用** 会保存 JSON 并重新导入生成的贴图；**还原** 会重新载入上次应用的状态。带着未保存的更改离开检视器会弹出保存/取消对话框。以前生成的旧版根级 JSON 选项字段会自动迁移。

## 遮罩贴图容器检视器

遮罩容器把四张可选源贴图的亮度打包到 R、G、B 和 A 通道。每个通道都有一个 `Texture2D` 字段和一个 **反转遮罩** 开关；空通道输出 `0`。**清除** 会清空全部四个通道。

![遮罩贴图容器检视器](/yky-toolkit/texture-mask-inspector.png)

遮罩检视器与图层容器共用相同的贴图选项、平台设置、应用与还原行为。
