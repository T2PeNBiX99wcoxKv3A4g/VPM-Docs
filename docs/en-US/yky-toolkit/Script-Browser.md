# Script Browser

**Script Browser** scans the C# scripts of a project, shows them in a folder tree with a details pane and lets you
search metadata and source code without leaving the window.

Open **Tools &gt; YKYToolkit &gt; Script Browser**.

![Script Browser window](/yky-toolkit/script-browser.png)

## Sources and scope

**Script Browser** scans every `.cs` script under `Assets/` and `Packages/`, including local and embedded packages. For
registry packages installed through the Package Manager, scripts are read from the resolved package cache and mapped
to Unity's `Packages/<name>/...` asset paths.

`Assets/` and `Packages/` are strictly separated:

- The **Scope** popup switches between **Assets**, **Packages** and **Both**.
- The folder tree always has separate **All Assets** and **All Packages** roots. With **Both**, an additional
  **All Sources** combined root is shown.
- Directory rows show the recursive script count and total line count.
- Script rows and the details pane show a source badge, the path and the counts.
- The header shows separate Assets, Packages and total counts.
- The result line shows shown/total scripts together with the Assets count and the Packages count.

## Browsing and actions

- Click a folder to filter the list to its subtree.
- Click a script to show its details.
- Double-click a script, or press **Open**, to open it in the script editor.
- **Ping** selects and reveals the script in the Project window.
- **Copy Path** copies the script's path; **Copy Summary** copies the details of the selected script.
- **Rescan** refreshes everything with a cancelable progress bar.

### Search

The search box filters the cached data without rescanning. It matches file names, paths, namespaces, types and base
types, attributes, MenuItem paths, the generated summary, methods, usings, `#if` defines and source code contents.
Whitespace-separated tokens are combined with AND, so every token must match. Source code matches show the line number
and a preview of the matched line in the details pane. **Clear** resets the search.

## Analysis

For each script the browser extracts:

- Namespace, usings and preprocessor defines.
- Types (classes, structs, interfaces, enums and records) with their base types and attributes.
- XML documentation or leading comment summaries.
- `MenuItem` commands.
- `CustomEditor` and `CustomPropertyDrawer` targets.
- Public and protected methods.

Each script is classified into a kind: EditorWindow, Editor, PropertyDrawer, AssetPostprocessor,
UdonSharpBehaviour, StateMachineBehaviour, MonoBehaviour, ScriptableObject, ScriptableSingleton, Editor Utility, Static
Class, Interface, Struct, Enum, Record, Delegate, Class or Unknown.

**What it does** is a short generated summary. It uses the documentation summary when it is meaningful; otherwise it
builds a heuristic summary from the kind, base type, attributes, menu items and main methods. Files without any parsed
type are described by file name, usings and line count instead.

The details pane shows:

| Field | Content |
|-------|---------|
| Path | Asset path of the script. |
| Source | Assets or Packages, matching the script's source badge. |
| Assembly | The nearest `.asmdef` assembly. |
| Lines | Line count of the file. |
| Namespace | Declared namespace, when present. |
| Kind | The detected script kind. |
| Types | Parsed types and their base types. |
| Attributes | Attributes found on the parsed types. |
| Menu Items | `MenuItem` paths and their commands. |
| Public methods | Count and names of public and protected methods. |
| Usings | Namespace imports. |
| Preprocessor defines | `#if` symbols used in the file. |
| What it does | The generated summary. |
| Source match | Line number and matched line when the script matched the search in its source code. |

Large and non-ASCII files are handled gracefully. Binary or oversized files are skipped and counted as skipped in the
scan result.
