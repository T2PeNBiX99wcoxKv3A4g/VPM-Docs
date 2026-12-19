# 图标生成器

图标生成器组件为 Modular Avatar 菜单渲染预览图标。无需手动绘制或捕获图标，只需让生成器指向描述菜单项显示内容的 Modular Avatar 组件，该包就会将该对象（或对象集合）渲染为透明 PNG，并分配到菜单项的 **图标** 字段。

图标在编辑器中随着你的操作生成并作为项目资源保存，因此它们在编辑器、预制体预览和虚拟形象构建中均可用：

- **MAEX Icon Generator** 读取同一对象上的 Modular Avatar Menu Item、Object Toggle 和 Shape Changer。
- **MAEX Icon Generator Of Reference** 渲染列表中引用的任意对象，并可选使用 **MAEX Extra Data - With Shape Key** 组件提供的形态键值。
- **MAEX Icon Generator Target** 是一个小型辅助组件，将已生成的图标复制到另一个 Menu Item。

图标渲染路径基于 [One Click Inventory](https://github.com/weasel-club/OneClickInventory)（MIT）；其许可证作为 `LICENSE-One-Click-Inventory` 包含在包中。

![MAEX Icon Generator 检视器](/modular-avatar-extensions/icon-generator.png)

## 共用检视器

三个图标生成器检视器共用相同的设置卡片。

| 字段 | 说明 |
| --- | --- |
| **图标** | 生成的 `Texture2D` 的只读预览。 |
| **预设** | 用于生成图标 `TextureImporter` 的可选 `Preset`。仅接受目标类型为 `TextureImporter` 的预设。所选预设按项目保存在编辑器首选项中，并由每个生成器使用。 |
| **宽度** | 缩放后生成图标的宽度。默认 `256`。 |
| **高度** | 缩放后生成图标的高度。默认 `256`。 |
| **生成图标** | 使用当前设置强制立即重新渲染。当此组件不是其 GameObject 上的活动生成器时禁用。 |
| **添加引用额外数据...** | 向此 GameObject 添加 `IExtraData` 组件的下拉菜单。在本包中唯一的条目是 **MAEX Extra Data - With Shape Key**。 |

生成图标时，PNG 的 `TextureImporter` 会设置为 **Alpha Is Transparency**，其 **Alpha Source** 设为 Input，然后应用所选预设（如果有）并重新导入导入器。

生成的图标以两个共用 40 字符 SHA-1 哈希名的文件存储在 `Assets/ModularAvatarExtensionsIconGenerator/` 中：

```
Assets/ModularAvatarExtensionsIconGenerator/
  <hash>.png      Generated icon texture
  <hash>.asset    ModularAvatarExtensionsIcon (stores iconNameWithLastTime)
```

哈希根据引用的对象、它们的网格、FBX 和材质的资源 GUID，以及形态键路径、名称和值计算得出。由于哈希不包含名称，渲染相同内容的两个生成器会共用一个图标文件。`.asset` 保存同样输入但包含资源文件修改时间的第二个哈希（`iconNameWithLastTime`），因此编辑 FBX 或材质会触发重新渲染，而在场景中移动组件不会。

选中 `ModularAvatarExtensionsIcon` 资源会显示其保存的 `iconNameWithLastTime` 哈希以及匹配的 PNG 预览。其检视器帮助文本为“此文件保存图标哈希值。”

## 图标生成工作流

1. 将描述菜单项（或你想绘制的对象）的 Modular Avatar 组件放在虚拟形象上。将 **MAEX Icon Generator** 或 **MAEX Icon Generator Of Reference** 添加到与 Modular Avatar Menu Item 相同的 GameObject 上。
2. 设置 **宽度**、**高度**，如有需要还可设置 **预设**。
3. 该包会检测更改并在后台渲染图标：它将引用的对象克隆到一个临时对象中，激活它们，将形态键值应用于 Skinned Mesh Renderer，在 21 层上使用临时相机以透明背景渲染它们，裁剪透明边框，并将结果缩放到目标尺寸。
4. 新的 PNG 会写入生成的图标文件夹，并分配到 Menu Item 的 **PortableControl.Icon** 字段（记录为可撤销的“更改图标”操作），同时生成器的 **图标** 字段会更新。
5. 构建虚拟形象时，NDMF 步骤 `io.github.ykysnk.ModularAvatarExtensions.IconGenerator`（Generating 阶段，显示名“Modular Avatar Extensions Icon Generator”）会将每个生成器生成的贴图写入其 GameObject 上 `ModularAvatarMenuItem` 的图标。

自动生成仅在编辑器中处于编辑模式且生成器位于场景中时运行；在编译、导入资源或进入播放模式时会跳过。没有解析到对象、或对象没有网格的生成器不会产生文件。仅更改 **宽度** 或 **高度** 不会改变哈希，因此请按下 **生成图标** 以新尺寸重新渲染。

## MAEX Icon Generator

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator**

该组件从同一 GameObject 上的 Modular Avatar 组件获取对象和形态键：

| 来源 | 绘制内容 |
| --- | --- |
| **MA Menu Item** | 必须位于同一 GameObject 上。其 `PortableControl.Icon` 接收生成的图标。 |
| **MA Object Toggle** | 除非 Menu Item 的控制类型为 **SubMenu**，否则为必填。对于普通菜单项，绘制切换组件的 **Objects** 列表。对于 **SubMenu**，子对象（包括未激活的）上的每个 `ModularAvatarObjectToggle` 会改为贡献其对象。 |
| **MA Shape Changer** | 可选。应用每个对象可解析的形态：其形态键名称和值，对于 **Set** 以外的更改类型则使用 `100`。 |

当对象上没有 `ModularAvatarMenuItem` 时，错误框会显示 **“未找到 "MA Menu Item" 组件。”**。当 Menu Item 不是 **SubMenu** 且没有 `ModularAvatarObjectToggle` 时，第二个错误框会显示 **“未找到 "MA Object Toggle" 组件。”**。这些只是检视器通知；缺少所需组件时不会生成任何内容。

## MAEX Icon Generator Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Of Reference**

![MAEX Icon Generator Of Reference 检视器](/modular-avatar-extensions/icon-generator-of-reference.png)

此变体不读取 Object Toggle 或 Shape Changer。而是渲染显式引用的对象列表，以及来自额外数据的可选形态键值。

- **对象引用** 是 `AvatarObjectReference` 条目的可重排序列表。每个条目相对于组件所在对象解析，可以指向虚拟形象上的任意对象。所有解析出的对象会一起渲染。
- 该组件仍然需要同一 GameObject 上的 **Modular Avatar Menu Item**；否则检视器会显示 **“未找到 "MA Menu Item" 组件。”**，并且生成的图标不会分配到菜单项。
- **添加引用额外数据...** 会在同一 GameObject 上添加额外数据组件。**MAEX Extra Data - With Shape Key** 会由此生成器读取：其 `ShapeKeyValueReference` 条目会应用到渲染的克隆对象上。

仅使用满足以下条件的形态键条目：其 **引用** 解析为 **对象引用** 列表中的某个 GameObject，该对象具有 `SkinnedMeshRenderer`，并且其 **形态键名称** 在该渲染器的共享网格上存在。小于等于 `0` 的值会被忽略。

## MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

这是一个仅在编辑器中使用的辅助组件，将另一个生成器生成的图标分配到其所在 GameObject 上的 Menu Item。它不渲染任何内容，也没有自己的设置卡片。

| 字段 | 说明 |
| --- | --- |
| **图标生成器** | 源生成器。接受 `MAEX Icon Generator` 或 `MAEX Icon Generator Of Reference`。 |

该组件需要同一 GameObject 上的 **Modular Avatar Menu Item**；否则检视器会显示 **“未找到 "MA Menu Item" 组件。”**。当对象在场景中处于激活状态时，只要两者不同，编辑器就会将源生成器当前的 **图标** 贴图复制到此对象 Menu Item 的 **PortableControl.Icon**。这样无需复制生成器，就能让多个菜单项共享一个生成的图标；复制后的分配会保存在 Menu Item 上。

![MAEX Icon Generator Target 检视器](/modular-avatar-extensions/icon-generator-target.png)

## 在一个对象上使用多个生成器

`MAEX Icon Generator` 和 `MAEX Icon Generator Of Reference` 可以同时放在同一个 GameObject 上（每种类型在每个对象上限制为一个）。只有对象上的第一个生成器组件会执行生成；其他组件会显示信息框 **“此组件不是第一个组件，图标生成已禁用。”**，且其 **生成图标** 按钮被禁用。活动的生成器会合并 GameObject 上所有生成器组件的对象和形态键值，并与它们共享生成的图标贴图和哈希。

## MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key 检视器](/modular-avatar-extensions/extra-data-with-shape-key.png)

此组件为 **MAEX Icon Generator Of Reference** 保存形态键值。它有一个可重排序列表 **形态键值**，其中每个条目都是一个 `ShapeKeyValueReference`：

- **引用** —— 指向应设置混合形状的对象的 `AvatarObjectReference`。
- **形态键名称** —— 从所引用对象上的 `SkinnedMeshRenderer` 读取的混合形状名称下拉菜单。当引用未解析到带有混合形状的渲染器时下拉菜单被禁用，没有形状时显示红色的 **Empty**，当网格不再包含该形状时以红色显示保存的名称。
- **值** —— 在渲染前应用于渲染器克隆对象的混合形状权重。仅应用正值。

仅当所引用对象也列在所属生成器的 **对象引用** 列表中时，条目才会被使用。

## 工具菜单

该包在 **Tools &gt; Modular Avatar EX** 下添加图标维护命令：

| 命令 | 说明 |
| --- | --- |
| **Apply Preset To All Icons** | 将当前选中的 TextureImporter 预设应用到 `Assets/ModularAvatarExtensionsIconGenerator` 中的每个 `*.png`。未选择预设时不做任何操作。 |
| **Force Generate All Icons In Scene** | 使用可取消的进度条重新生成已打开场景中的每个生成器。 |
| **Clean Unused Icons** | 删除内存中没有任何生成器引用、也没有被 `Assets` 和 `Packages` 的任何场景或预制体中的 `iconName` 字段引用的已生成图标。需要将 **Project Settings &gt; Editor &gt; Asset Serialization** 设置为 **Force Text**。 |
| **Clean Empty Icons** | 删除不可用的已生成文件：名称不是 40 个字符的小写十六进制哈希、完全透明的 PNG、缺失 PNG 一半的文件，或没有对应 `.png` 的孤立 `.asset`。 |

两个清理命令都会请求确认，并删除匹配的 `.png` 和 `.asset` 文件对。

## 渲染细节

这些组件的编辑器部分由所有生成器共用。渲染图标时，它会：

- 将每个引用的 GameObject 克隆到临时隐藏根对象下并激活克隆对象，因此未激活的切换对象仍会出现在图标中。
- 将形态键权重应用到克隆的 Skinned Mesh Renderer。仅设置索引有效且权重大于 `0` 的形态。
- 将克隆对象移动到 `21` 层，这是临时相机剔除遮罩唯一包含的层。
- 用面向对象的临时相机以透明背景为合并后的渲染器边界取景。
- 渲染到 `2048 x 2048` 的 RGBA 渲染贴图，读取像素，裁剪完全透明的边框，然后将结果缩放到 **宽度** × **高度** 并编码为 PNG。
- 写入 `<hash>.png` 和 `<hash>.asset`，更新资源上的 `iconNameWithLastTime`，以 alpha 透明设置重新导入 PNG，如果所选预设的目标是 `TextureImporter` 则应用该预设，并将贴图分配到 Menu Item。

只有 GameObject 上的第一个生成器会执行此工作。同一对象上的其他生成器组件会复制第一个生成器的贴图和图标名称，而不是自行渲染。

## 检视器警告

| 消息 | 组件 | 出现时机 |
| --- | --- | --- |
| 未找到 "MA Menu Item" 组件。 | Icon Generator、Icon Generator Of Reference、Icon Generator Target | GameObject 没有 `ModularAvatarMenuItem`。 |
| 未找到 "MA Object Toggle" 组件。 | Icon Generator | Menu Item 不是 **SubMenu**，且 GameObject 没有 `ModularAvatarObjectToggle`。 |
| 此组件不是第一个组件，图标生成已禁用。 | Icon Generator、Icon Generator Of Reference | GameObject 上另一个生成器组件排在前面。**生成图标** 按钮被禁用。 |

Menu Item 和 Object Toggle 警告是错误框；非首个组件的通知是信息框。警告仅用于显示：组件仍会向编辑器检查器注册，但在添加缺失组件前不会解析出任何有效对象。

## 图标资源与哈希

`ModularAvatarExtensionsIcon` 是位于每个生成的 PNG 旁边的小型 `ScriptableObject`。它保存两项状态：

- 生成器的 `iconName`，即命名 PNG 和资源的 40 字符 SHA-1 哈希。
- `iconNameWithLastTime`，第二个 SHA-1 哈希，还包含每个材质资源和 FBX 文件的最后写入时间。

当对象或形态键发生变化时，生成器会计算新哈希并渲染新文件；旧文件不会自动删除，这正是 **Clean Unused Icons** 的用途。当磁盘上仅修改了 FBX 或材质文件时，普通哈希保持不变，但时间戳哈希会改变，因此图标会重新渲染到同一路径。时间戳哈希也让生成器能够注意到在 Unity 之外所做的编辑。

构建时，NDMF 步骤不渲染任何内容，也不读取这些哈希；它只将每个生成器已序列化的 `IconTexture` 复制到同一 GameObject 上 `ModularAvatarMenuItem` 的 `PortableControl.Icon`。Icon Generator Target 条目由编辑器 ticker 在对象于场景中处于激活状态时进行同步。

## 疑难解答

- **添加组件后没有出现图标。** 检查错误框：生成器需要同一 GameObject 上的 `ModularAvatarMenuItem`，且 `MAEX Icon Generator` 还需要 `ModularAvatarObjectToggle`，除非 Menu Item 是 **SubMenu**。确认引用解析到带有含网格渲染器的对象。
- **更改宽度或高度后图标保持不变。** 尺寸不属于哈希的一部分。按下 **生成图标** 以新尺寸重新渲染现有图标名称。
- **编辑模型或材质后图标保持不变。** 时间戳哈希会在下一次自动检查时检测到（编辑器空闲时每 2 到 10 秒检查一次）。按下 **生成图标** 强制执行，或使用 **Tools &gt; Modular Avatar EX &gt; Force Generate All Icons In Scene**。
- **形态键值没有效果。** **MAEX Extra Data - With Shape Key** 中引用的对象必须同时列在同一 GameObject 上 `MAEX Icon Generator Of Reference` 的 **对象引用** 中，必须使用包含该混合形状的 `SkinnedMeshRenderer`，并且必须具有正值。
- **生成的图标被分配到错误的条目。** `MAEX Icon Generator` 和 `MAEX Icon Generator Of Reference` 会写入其自身 GameObject 上的 `ModularAvatarMenuItem`。使用 **MAEX Icon Generator Target** 并将其 **图标生成器** 字段设为该生成器，以将相同图标复制到另一个 Menu Item。
- **Clean Unused Icons 拒绝运行。** 将 **Project Settings &gt; Editor &gt; Asset Serialization** 设置为 **Force Text**；该命令会扫描序列化的场景和预制体文件以查找 `iconName` 引用。

## 要求与限制

- Modular Avatar（`nadena.dev.modular-avatar`）提供 Menu Item、Object Toggle 和 Shape Changer 组件，以及图标步骤所运行的 NDMF 构建管线。
- 生成仅在编辑器中进行；PNG 在构建前就已经生成并分配。构建时，该步骤只将生成器序列化的贴图引用写入菜单项。
- 生成和自动检查仅适用于场景对象，不适用于场景外的预制体资源。放入场景中的预制体实例会正常工作。
- 图标只有在成功生成后才存在：没有解析到对象、或只解析到没有网格的对象的生成器不会写入任何内容，并让 Menu Item 的图标保持不变。

## 参见

- [概览](./Overview.md)
- [安装](./Installation.md)
- [虚拟形象与渲染](./Avatar-and-Rendering.md)
