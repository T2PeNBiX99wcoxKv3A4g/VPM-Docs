# 脚本浏览器

**脚本浏览器** 扫描项目中的 C# 脚本，在文件夹树和详细信息窗格中显示它们，并让你无需离开窗口就能搜索元数据和源代码。

从 **Tools &gt; YKYToolkit &gt; Script Browser** 打开。

![脚本浏览器窗口](/yky-toolkit/script-browser.png)

## 来源与范围

**脚本浏览器** 扫描 `Assets/` 和 `Packages/` 下的所有 `.cs` 脚本，包括本地包和嵌入式包。对于通过 Package Manager 安装的注册表包，脚本从解析后的包缓存读取，并映射为 Unity 的 `Packages/<name>/...` 资源路径。

`Assets/` 和 `Packages/` 严格分开：

- **范围** 下拉菜单在 **Assets**、**Packages** 和 **Both** 之间切换。
- 文件夹树始终有独立的 **All Assets** 和 **All Packages** 根节点。选择 **Both** 时还会额外显示 **All Sources** 合并根节点。
- 目录行显示递归脚本数和总行数。
- 脚本行和详细信息窗格显示来源标记、路径和数量。
- 标题栏分别显示 Assets、Packages 和合计数量。
- 结果行显示当前显示 / 总数脚本数，以及 Assets 数量和 Packages 数量。

## 浏览与操作

- 点击文件夹会把列表筛选到该子树。
- 点击脚本会显示其详细信息。
- 双击脚本或点击 **打开** 会在脚本编辑器中打开它。
- **Ping** 会在 Project 窗口中选中并显示该脚本。
- **复制路径** 复制脚本路径；**复制摘要** 复制所选脚本的详细信息。
- **重新扫描** 会带可取消的进度条刷新全部内容。

### 搜索

搜索框直接筛选已缓存的数据，不会重新扫描。匹配范围包括文件名、路径、命名空间、类型及基类型、特性、MenuItem 路径、生成的摘要、方法、using、`#if` 定义以及源代码内容。以空白分隔的词元按 AND 组合，所有词元都必须匹配。源代码匹配时，详细信息窗格会显示行号和匹配行预览。**清除** 重置搜索。

## 分析

浏览器会从每个脚本中提取：

- 命名空间、using 和预处理器定义。
- 类型（类、结构体、接口、枚举和记录）及其基类型和特性。
- XML 文档注释或前导注释摘要。
- `MenuItem` 命令。
- `CustomEditor` 和 `CustomPropertyDrawer` 目标。
- public 和 protected 方法。

每个脚本都会被归类为一种类型：EditorWindow、Editor、PropertyDrawer、AssetPostprocessor、UdonSharpBehaviour、StateMachineBehaviour、MonoBehaviour、ScriptableObject、ScriptableSingleton、Editor Utility、Static Class、Interface、Struct、Enum、Record、Delegate、Class 或 Unknown。

**用途** 是自动生成的简短摘要。文档摘要有意义时会直接使用；否则会根据类型、基类型、特性、菜单项和主要方法按启发式规则生成。没有解析出任何类型的文件则用文件名、using 和行数来描述。

详细信息窗格显示：

| 字段 | 内容 |
|------|------|
| 路径 | 脚本的资源路径。 |
| 来源 | 与脚本来源标记一致的 Assets 或 Packages。 |
| 程序集 | 最近的 `.asmdef` 程序集。 |
| 行数 | 文件的行数。 |
| 命名空间 | 声明的命名空间（如有）。 |
| 种类 | 检测到的脚本种类。 |
| 类型 | 解析出的类型及其基类型。 |
| 特性 | 解析出的类型上找到的特性。 |
| 菜单项 | `MenuItem` 路径及其命令。 |
| public 方法 | public 和 protected 方法的数量与名称。 |
| using | 命名空间导入。 |
| 预处理器定义 | 文件中使用的 `#if` 符号。 |
| 用途 | 自动生成的摘要。 |
| 源码匹配 | 脚本在源代码中命中搜索时的行号与匹配行。 |

对大文件和非 ASCII 文件也能妥善处理。二进制文件或过大的文件会被跳过，并在扫描结果中计入跳过数量。
