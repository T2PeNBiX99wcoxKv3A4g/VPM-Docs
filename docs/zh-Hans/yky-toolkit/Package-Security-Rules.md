# 包安全规则

YKY Toolkit 会在导入前扫描 `.unitypackage` 内容，而不执行其中的任何包代码。检查由 JSON 规则驱动，因此无需更改 C# 扫描器即可查看、扩展或替换检测项。

![包安全规则窗口](/yky-toolkit/package-security-rules.png)

## 规则运行位置

扫描在[包导入窗口](./Package-Import.md)中、导入按钮启用之前运行。规则会检查归档路径与元数据、脚本和文本内容、从二进制文件中提取的字符串以及二进制文件头。检查结果会按严重级别报告：

| 严重级别 | 对导入的影响 |
|----------|--------------|
| `Info` | 仅显示；不阻止导入。 |
| `Warning` | 显示 **WARN** 徽章；不阻止导入。 |
| `High` | 在勾选 **仍然导入（不推荐）** 之前阻止导入；显示 **RISK** 徽章。 |
| `Critical` | 在勾选 **仍然导入（不推荐）** 之前阻止导入；显示 **RISK** 徽章。 |

扫描是静态模式与元数据检查。结果干净并不能证明包是安全的。

## 内置规则

包在 `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/` 下附带 **52 条内置规则**。它们始终会被加载，无需网络连接，并且无法从项目窗口编辑。它们涵盖：

| 分组 | 规则查找的内容 | 示例 |
|-------|-------------------------|----------|
| 代码执行与加载 | 外部进程、shell 工具、动态程序集加载、运行时代码生成。 | `cs.process-launch`, `cs.dynamic-assembly-load`, `cs.reflection-emit`, `shell-tool` |
| 本机代码 | P/Invoke 导入、本机导出、进程注入与按键捕获 API。 | `cs.native-import`, `cs.native-export`, `cs.dangerous-native-api`, `bin.dangerous-native-api` |
| 网络与数据外泄 | HTTP 客户端、获取/下载/上传调用、DNS 查询、原始套接字、监听器、内嵌浏览器、硬编码远程 URL、下载并执行的组合、webhook/paste/tunnel 端点。 | `cs.network-client`, `cs.network-fetch`, `cs.raw-socket`, `cs.remote-endpoint`, `cs.download-and-execute`, `script.network-download`, `script.exfil-endpoint`, `bin.network-client` |
| 持久化与自动运行 | 注册表 Run 键、计划任务、服务、启动文件夹、cron/systemd/LaunchAgents 以及编辑器加载钩子。 | `persistence-command`, `script.persistence-unix`, `cs.editor-auto-run` |
| 防御规避与混淆 | AMSI/Defender/ETW 篡改、反调试、防火墙或卷影副本篡改、编码命令、长 Base64 或字节序列。 | `cs.anti-security`, `cs.anti-debugging`, `script.defense-evasion-command`, `script.powershell-encoded`, `cs.base64-decode`, `cs.obfuscated-bytes` |
| 凭据与机密 | 浏览器凭据、令牌、私钥、钱包文件、凭据转储工具以及 LSASS/SAM 转储。 | `cs.credential-access`, `cs.credential-dumping` |
| 文件类型与结构 | DLL、可执行文件、脚本、启用宏的 Office 文件、嵌套包、git 钩子、不安全路径以及无效的 PE/ELF/Mach-O/MSI 文件头。 | `file.dll-import`, `file.executable-import`, `file.high-risk-type`, `file.office-macro`, `file.nested-package`, `file.git-hook`, `file.invalid-pe`, `path.traversal` |
| 二进制字符串 | 在编译文件中发现的 shell 工具、持久化、安全篡改、动态加载、网络上传和远程端点。 | `bin.shell-tool`, `bin.persistence`, `bin.anti-security`, `bin.dynamic-assembly`, `bin.network-upload`, `bin.remote-endpoint` |

完整的规则文件是精确模式和严重级别的参考。下文以及包中的 `Editor/SecurityRules/README.md` 记录了 JSON 架构。

## 规则窗口

打开 **Tools &gt; YKYToolkit &gt; Package Security Rules**，或使用[首选项](./Preferences.md)中的 **打开规则窗口**。该窗口用于管理项目规则和远程链接。

### 远程规则链接

- 输入 `http` 或 `https` URL 并按 **添加链接** 保存该链接。链接全局存储，因此在其他项目中也可用；它们不会被自动下载。
- **安装 / 更新** 会从 URL 下载 JSON、验证它，并只将其写入当前项目的 `UserSettings/YKYToolkit/SecurityRules/` 下。安装记录保存在 `UserSettings/YKYToolkit/PackageSecurityRules.installed.json` 中。
- **卸载** 会删除已安装的项目规则文件及其安装记录。全局链接仍然保留。
- **移除链接** 会移除全局链接。之前安装的项目文件会保留，并成为 `Local` 规则；在该规则的 Project Rules 行上点击 **删除**（或重新添加链接并使用 **卸载**）即可移除该文件。
- **刷新** 重新加载列表；**打开规则文件夹** 会在需要时创建项目规则文件夹，并在操作系统的文件管理器中显示它。

### 项目规则

`<project>/UserSettings/YKYToolkit/SecurityRules/` 中的每个 `*.json` 文件都会作为项目规则加载。列表会显示规则来源、严重级别、标题、规则 ID、文件名和来源 URL；当文件无效时还会显示错误行。

| 来源 | 含义 |
|--------|---------|
| `Network` | 该文件被记录为从远程链接列表中仍然存在的 URL 安装。 |
| `Local` | 文件位于项目规则文件夹中，但当前未登记为网络下载。这包括手动复制的文件，以及链接被移除后保留的已安装文件。 |
| `Legacy local` | 从旧的合并文件 `UserSettings/YKYToolkit/PackageSecurityRules.json` 加载的规则。 |

来源为 `Local` 或 `Legacy local` 的行带有 **删除** 按钮：

- 对 `Local` 行点击 **删除** 会从 `UserSettings/YKYToolkit/SecurityRules/` 中移除该规则的 JSON 文件，并清除该文件的任何安装记录。其他项目规则和全局远程链接保持不变。
- 对 `Legacy local` 行点击 **删除** 会从 `PackageSecurityRules.json` 中移除该规则。移除最后一条规则时，或者旧版文件无效且没有可用规则时，文件本身也会被删除。
- 网络规则通过远程规则链接中的 **卸载** 移除；内置规则无法从项目中删除。
- 如果删除失败，原因会显示在 Project Rules 工具栏下方，而不会删除其他任何内容。

具有相同 `id` 的项目规则会覆盖内置或旧版规则。带有 `"disabled": true` 的规则会保留在磁盘上，但会被扫描器跳过。无效的规则文件不会中止扫描；它们会以 **无效的规则文件** 和原因列出。

## 规则格式

规则是 UTF-8 JSON 文件，每个文件一条规则，最大 1 MB。`schema` 为 `1`。

```json
{
  "schema": 1,
  "id": "cs.example-rule",
  "category": "Execution",
  "severity": "High",
  "title": "Example rule",
  "description": "Shown in the security check panel.",
  "disabled": false,
  "match": {
    "extensions": [".cs", ".csx"],
    "notExtensions": [".txt"],
    "pathRegex": "(^|/)Editor/",
    "fileNameRegex": "^Evil",
    "minBytes": 0,
    "maxBytes": 0,
    "conditions": [
      {
        "type": "regex",
        "scope": "text",
        "pattern": "Process\\.Start\\s*\\(",
        "ignoreCase": true,
        "stripComments": true
      }
    ]
  }
}
```

### 顶层字段

| 字段 | 说明 |
|-------|-------------|
| `schema` | 必须为 `1`（缺失或为 `0` 时按版本 1 处理）。 |
| `id` | 唯一的规则 ID。具有相同 ID 的项目规则会覆盖内置或旧版规则。 |
| `category` | 在检查结果中显示的任意分类，例如 `Execution`、`Network` 或 `Custom`。 |
| `severity` | `Info`、`Warning`、`High` 或 `Critical`。 |
| `title` / `description` | 在检查结果中显示的文本；可以是纯文本或本地化键。 |
| `titleKey` / `descriptionKey` | 本地化键；存在时优先于 `title` / `description`。 |
| `disabled` | 可选；`true` 会保留文件但跳过该规则。 |
| `match` | 必需对象，描述哪些文件和内容会触发该规则。 |

### 匹配元数据

所有字段都是可选的，且默认按 AND 组合，除非另有说明：

| 字段 | 说明 |
|-------|-------------|
| `extensions` | 允许的扩展名，可带或不带前导点（`".cs"` 或 `"cs"`）。省略或为空表示任意扩展名；`"*"` 是通配符。 |
| `notExtensions` | 要排除的扩展名。 |
| `pathRegex` | 针对规范化包路径测试的 .NET 正则表达式。 |
| `fileNameRegex` | 仅针对文件名测试的 .NET 正则表达式。 |
| `minBytes` / `maxBytes` | 文件大小边界，单位为字节；`0` 表示无限制。 |

### 条件

`match.conditions` 是可选的。省略或为空时，规则仅基于元数据，并对每个匹配的文件报告一次。存在条件时，**所有** 条件都必须匹配，规则才会触发。

#### 正则条件

```json
{
  "type": "regex",
  "scope": "text",
  "pattern": "DownloadString|WebClient",
  "ignoreCase": true,
  "multiline": false,
  "dotAll": false,
  "stripComments": true,
  "wholeText": false,
  "negate": false
}
```

- `scope`：`text`（默认）将文件作为 UTF-8 文本读取；`strings` 会先从二进制文件中提取 ASCII 和 UTF-16LE 字符串。
- `ignoreCase`、`multiline`、`dotAll`：标准 .NET 正则表达式选项。
- `stripComments`：对于 `.cs` 和 `.csx`，在匹配前移除 C# 注释。
- `wholeText`：`false`（默认）逐行匹配并报告每个匹配行；`true` 会匹配一次整个文本。多行/`dotAll` 或模式包含换行符时也会切换为全文本匹配。
- `negate`：`true` 表示模式 **未** 找到时通过。

#### 十六进制条件

```json
{
  "type": "hex",
  "hex": "4D 5A",
  "offset": 0,
  "anywhere": false,
  "negate": false
}
```

- `hex`：十六进制字节；接受空格、`:`、`-`、`_` 以及前导 `0x`。
- `offset`：当 `anywhere` 为 `false` 时使用的字节偏移量（默认 `0`）。
- `anywhere`：`true` 时在整个文件中搜索这些字节。
- `negate`：`true` 表示这些字节 **不存在** 时通过，无效 PE/ELF/Mach-O/MSI 文件头规则即使用该选项。

## 规则文件位置

| 位置 | 用途 |
|----------|---------|
| `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/*.json` | 随包附带的内置规则。 |
| `<project>/UserSettings/YKYToolkit/SecurityRules/*.json` | 项目规则，包括本地文件和已安装的网络下载规则。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.installed.json` | 网络下载规则的安装记录；仅含元数据。 |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.json` | 旧版合并规则文件，仍会作为 `Legacy local` 规则加载以保持兼容。 |

项目的 `UserSettings/` 文件夹是本地项目状态；通常会被版本控制忽略。
