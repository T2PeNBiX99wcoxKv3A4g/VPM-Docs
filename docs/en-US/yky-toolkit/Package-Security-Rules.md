# Package Security Rules

YKY Toolkit scans `.unitypackage` contents before import without executing any package code. The checks are driven
by JSON rules, so detections can be reviewed, extended or replaced without changing the C# scanner.

![Package Security Rules window](/yky-toolkit/package-security-rules.png)

## Where the rules run

The scan runs inside the [Package Import window](./Package-Import.md) before the import buttons are enabled. Rules
check archive paths and metadata, script and text content, strings extracted from binaries, and binary headers.
Findings are reported with a severity:

| Severity | Effect on import |
|----------|------------------|
| `Info` | Shown only; does not block. |
| `Warning` | Shown with a **WARN** badge; does not block. |
| `High` | Blocks import until **Import anyway (not recommended)** is checked; **RISK** badge. |
| `Critical` | Blocks import until **Import anyway (not recommended)** is checked; **RISK** badge. |

The scan is a static pattern and metadata check. A clean result does not prove that a package is safe.

## Built-in rules

The package ships **52 built-in rules** under `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/`.
They are always loaded, need no network connection, and cannot be edited from the project window. They cover:

| Group | What the rules look for | Examples |
|-------|-------------------------|----------|
| Code execution and loading | External processes, shell tools, dynamic assembly loading, runtime code generation. | `cs.process-launch`, `cs.dynamic-assembly-load`, `cs.reflection-emit`, `shell-tool` |
| Native code | P/Invoke imports, native exports, process-injection and key-capture APIs. | `cs.native-import`, `cs.native-export`, `cs.dangerous-native-api`, `bin.dangerous-native-api` |
| Network and exfiltration | HTTP clients, fetch/download/upload calls, DNS lookups, raw sockets, listeners, embedded browsers, hardcoded remote URLs, download-and-execute combinations, webhook/paste/tunnel endpoints. | `cs.network-client`, `cs.network-fetch`, `cs.raw-socket`, `cs.remote-endpoint`, `cs.download-and-execute`, `script.network-download`, `script.exfil-endpoint`, `bin.network-client` |
| Persistence and auto-run | Registry Run keys, scheduled tasks, services, startup folders, cron/systemd/LaunchAgents and editor load hooks. | `persistence-command`, `script.persistence-unix`, `cs.editor-auto-run` |
| Defense evasion and obfuscation | AMSI/Defender/ETW tampering, anti-debugging, firewall or shadow-copy tampering, encoded commands, long Base64 or byte sequences. | `cs.anti-security`, `cs.anti-debugging`, `script.defense-evasion-command`, `script.powershell-encoded`, `cs.base64-decode`, `cs.obfuscated-bytes` |
| Credentials and secrets | Browser credentials, tokens, private keys, wallet files, credential dumping tools and LSASS/SAM dumps. | `cs.credential-access`, `cs.credential-dumping` |
| File types and structure | DLLs, executables, scripts, macro-enabled Office files, nested packages, git hooks, unsafe paths and invalid PE/ELF/Mach-O/MSI headers. | `file.dll-import`, `file.executable-import`, `file.high-risk-type`, `file.office-macro`, `file.nested-package`, `file.git-hook`, `file.invalid-pe`, `path.traversal` |
| Binary strings | Shell tools, persistence, security tampering, dynamic loading, network upload and remote endpoints found in compiled files. | `bin.shell-tool`, `bin.persistence`, `bin.anti-security`, `bin.dynamic-assembly`, `bin.network-upload`, `bin.remote-endpoint` |

The full rule files are the reference for exact patterns and severities. The JSON schema is documented below and
in `Editor/SecurityRules/README.md` in the package.

## Rules window

Open **Tools &gt; YKYToolkit &gt; Package Security Rules**, or use **Open Rules Window** in
[Preferences](./Preferences.md). The window manages project rules and remote links.

### Remote Rule Links

- Enter an `http` or `https` URL and press **Add Link** to save the link. Links are stored globally, so they are
  available in other projects; they are not downloaded automatically.
- **Install / Update** downloads the JSON from the URL, validates it, and writes it into this project only under
  `UserSettings/YKYToolkit/SecurityRules/`. The installation is recorded in
  `UserSettings/YKYToolkit/PackageSecurityRules.installed.json`.
- **Uninstall** deletes the installed project rule file and its installation record. The global link remains.
- **Remove Link** removes the global link. A previously installed project file is kept and becomes a **Local** rule;
  use **Delete** on that rule's Project Rules row (or re-add the link and use **Uninstall**) to remove the file.
- **Refresh** reloads the lists; **Open Rules Folder** creates the project rules folder if needed and reveals it in
  the OS file manager.

### Project Rules

Every `*.json` file in `<project>/UserSettings/YKYToolkit/SecurityRules/` is loaded as a project rule. The list shows
the rule origin, severity, title, rule ID, file name and source URL, plus an error line when a file is invalid.

| Origin | Meaning |
|--------|---------|
| `Network` | The file is recorded as installed from a URL that is still in the Remote Rule Links list. |
| `Local` | The file is in the project rules folder but is not currently registered as a network download. This includes files copied in manually and installed files after their link was removed. |
| `Legacy local` | Rules loaded from the older combined `UserSettings/YKYToolkit/PackageSecurityRules.json` file. |

Rows with **Local** or **Legacy local** origin have a **Delete** button:

- **Delete** on a Local row removes the rule's JSON file from `UserSettings/YKYToolkit/SecurityRules/` and clears any
  installation record for that file. Other project rules and the global remote links stay untouched.
- **Delete** on a Legacy local row removes that rule from `PackageSecurityRules.json`. When the last rule is removed,
  or when the legacy file is invalid and has no usable rule, the file itself is deleted.
- Network rules are removed with **Uninstall** in Remote Rule Links; built-in rules cannot be deleted from the project.
- If a deletion fails, the reason is shown under the Project Rules toolbar instead of deleting anything else.

Project rules override built-in or legacy rules with the same `id`. A rule with `"disabled": true` is kept on disk but
skipped by the scanner. Invalid rule files do not stop the scan; they are listed with **Invalid rule file** and the
reason.

## Rule format

Rules are UTF-8 JSON files, one rule per file, up to 1 MB. `schema` is `1`.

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

### Top-level fields

| Field | Description |
|-------|-------------|
| `schema` | Must be `1` (missing or `0` is treated as version 1). |
| `id` | Unique rule ID. Project rules override built-in or legacy rules with the same ID. |
| `category` | Free-form category shown in findings, such as `Execution`, `Network` or `Custom`. |
| `severity` | `Info`, `Warning`, `High` or `Critical`. |
| `title` / `description` | Text shown in findings; can be plain text or a localization key. |
| `titleKey` / `descriptionKey` | Localization keys; when present they take precedence over `title` / `description`. |
| `disabled` | Optional; `true` keeps the file but skips the rule. |
| `match` | Required object describing which files and contents trigger the rule. |

### Match metadata

All optional and combined with AND unless noted:

| Field | Description |
|-------|-------------|
| `extensions` | Allowed extensions, with or without a leading dot (`".cs"` or `"cs"`). Omitted or empty means any extension; `"*"` is a wildcard. |
| `notExtensions` | Extensions to exclude. |
| `pathRegex` | .NET regular expression tested against the normalized package path. |
| `fileNameRegex` | .NET regular expression tested against the file name only. |
| `minBytes` / `maxBytes` | File size bounds in bytes; `0` means no bound. |

### Conditions

`match.conditions` is optional. When omitted or empty the rule is metadata-only and reports every matching file once.
When present, **all** conditions must match before the rule fires.

#### Regex condition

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

- `scope`: `text` (default) reads the file as UTF-8 text; `strings` extracts ASCII and UTF-16LE strings from
  binaries first.
- `ignoreCase`, `multiline`, `dotAll`: standard .NET regex options.
- `stripComments`: for `.cs` and `.csx`, removes C# comments before matching.
- `wholeText`: `false` (default) matches line by line and reports each matching line; `true` matches the whole text
  once. Multiline/dotAll or a pattern containing a newline also switches to whole-text matching.
- `negate`: `true` passes when the pattern is **not** found.

#### Hex condition

```json
{
  "type": "hex",
  "hex": "4D 5A",
  "offset": 0,
  "anywhere": false,
  "negate": false
}
```

- `hex`: hexadecimal bytes; spaces, `:`, `-`, `_` and a leading `0x` are accepted.
- `offset`: byte offset used when `anywhere` is `false` (default `0`).
- `anywhere`: `true` searches the whole file for the bytes.
- `negate`: `true` passes when the bytes are **not** present, as used by the invalid PE/ELF/Mach-O/MSI header rules.

## Rule file locations

| Location | Purpose |
|----------|---------|
| `Packages/io.github.ykysnk.yky-toolkit/Editor/SecurityRules/Builtin/*.json` | Built-in rules shipped with the package. |
| `<project>/UserSettings/YKYToolkit/SecurityRules/*.json` | Project rules, both local files and installed network downloads. |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.installed.json` | Installation records for network-downloaded rules; metadata only. |
| `<project>/UserSettings/YKYToolkit/PackageSecurityRules.json` | Legacy combined rule file, still loaded as `Legacy local` rules for compatibility. |

The project `UserSettings/` folder is local project state; it is normally ignored by version control.
