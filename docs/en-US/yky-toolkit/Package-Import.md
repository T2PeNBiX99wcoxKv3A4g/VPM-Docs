# Package Import Window

YKY Toolkit replaces Unity's **Import Unity Package** dialog with a UI Toolkit window that adds asset previews and
a static security scan before anything is imported. The replacement is on by default and can be turned off with
**Use YKY Toolkit package import window** in [Preferences](./Preferences.md); turning it off restores Unity's original
dialog.

The window still uses Unity's package import wizard for the actual import, project-setting steps and cancellation.
Only the window presentation is replaced, so the import result is the same and the feature works without
`jp.lilxyzw.editortoolbox`.

![Package Import window](/yky-toolkit/package-import.png)

## Opening it

Use any normal way to import a `.unitypackage`:

- **Assets &gt; Import Package &gt; Custom Package...** and choose the package.
- Double-click a `.unitypackage` file in the Project window.
- Drag a `.unitypackage` file into the Project window.

When the package has already been imported in full, the left side shows **Nothing to import!** and **OK** closes the
window.

## Layout

The window has two columns and a footer:

- **Left — package contents**: the tree of imported assets and, for packages that override project settings, the
  **Import Settings Overrides** folder. **All** and **None** select or clear every item. Each row shows status badges
  such as **New**, **Changed** or **Override**, and **WARN** or **RISK** when the security scan has findings for that
  file. Click a row to preview it and toggle whether it is included in the import. Folder hierarchy guide lines are
  shown by default and can be turned off in [Preferences](./Preferences.md).
- **Right — preview and security check**: the **Preview** card shows the selected item, and the **Security Check** card
  shows the result of the static scan for the whole package.
- **Footer**: **Cancel** closes the import without changing the project. Single-step packages show **Import**; packages
  with project-setting overrides use **Next** / **Back** between the asset and settings steps.

## Previews

Select a file in the tree to preview it:

| Asset type | Preview |
|------------|---------|
| Images and textures | The image, loaded from the package on demand. |
| Materials | A lit material ball rendered in the editor; drag to rotate it, hold `Shift` for faster rotation and double-click to reset. |
| Models (`.fbx`, `.obj`, `.mesh`) | A static triangle preview; drag, `Shift` and double-click work the same as for materials. |
| Prefabs | The preview image stored in the package. |
| Text assets | The full file text with line numbers, when it decodes as text. |
| Other types | A type icon and a short message when no preview exists. |

Large files are read from the package only when selected rather than decoding the whole package up front. If an
asset is too large to inspect or cannot be decoded, the card explains why and falls back to the full package preview
image when one is available. Selecting a folder shows how many direct items it contains.

## Security Check

Before importing, the window runs a static scan of the package without executing any of its code. It reads the
archive contents, checks paths, file types and executable headers, and evaluates scripts and binaries against the
bundled [Package Security Rules](./Package-Security-Rules.md).

- A clean package shows **No suspicious patterns detected** together with how many files, scripts and binaries were
  scanned.
- When findings exist, the summary shows the **Critical / High / Warning** counts and the list shows each finding with
  its severity, rule, file, line number where available and evidence.
- **WARN** marks findings up to Warning; **RISK** marks High or Critical findings on that file.
- Click a finding to jump to its file in the tree and open a popup with the complete finding details and the matched source snippet.
- When the highest severity is **High** or **Critical**, the import is blocked: **Import** stays disabled until
  **Import anyway (not recommended)** is checked. Warning-only packages can be imported normally.

The scan is a static pattern check, not proof that a package is safe. Review the findings and the preview before
importing packages from sources you do not fully trust.

## When the security scan is still running

The **Security Check** card shows **Scanning package...** while the background scan runs. Until it completes, the
header summary shows that the package is waiting for the result and the import action is gated on the scan. A package
whose archive cannot be read is reported in the same card instead of silently being treated as safe.
