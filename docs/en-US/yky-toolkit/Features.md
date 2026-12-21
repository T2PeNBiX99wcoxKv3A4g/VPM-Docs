# Features

Everything the toolkit adds, grouped by where it appears. The linked pages document the details.

## Windows

- [**UPM Installer**](./UPM-Installer.md) — installs, removes and updates UPM packages; saved package lists per
  project; a maker that copies a list as JSON; an update check that adds only packages with a newer version.
- [**Package Import**](./Package-Import.md) — replaces Unity's Import Unity Package dialog with a UI Toolkit window
  showing the package tree, previews for textures, materials, models, prefabs and text, and a static security scan
  before import.
- [**Package Security Rules**](./Package-Security-Rules.md) — JSON-driven static rules behind the package security
  scan, with 52 bundled built-in rules, per-project rules, a legacy rule loader and global remote rule links.
- [**Import Watcher**](./Import-Watcher.md) — one log per editor session of the assets Unity imported, grouped by date
  and time; search, refresh and clear; missing assets are shown in red.
- [**Import Watcher Settings**](./Import-Watcher.md) — highlight colour and duration, per-extension colours and the
  size of the history.
- [**Delete History**](./Import-Watcher.md) — paths deleted or recreated during the session, with path, GUID,
  extension and time; copy either value; a configurable record limit.
- [**Unity Resource Monitor**](./Tools.md) — seven live counters, refreshed every 100 ms.
- [**Transform Expression Help**](./Transform-Inspector.md) — searchable cheat sheet of every expression, with
  click-to-copy examples.
- [**Folder Icons**](./Folder-Icons.md) — assigns a per-folder Project-window icon stored inside the folder as
  `FolderIcon.asset` and `FolderIcon.<ext>`, with external image import and a custom asset Inspector.
- [**Texture Containers**](./Texture-Containers.md) — `.ykytexcontainer` and `.ykymaskcontainer` assets that generate a
  `Texture2D` from layers or packed mask channels, with advanced texture options and per-platform overrides.
- [**Animator Parameter Curves**](./Animator-Parameter-Curves.md) — edits root Animator parameter curves, adds keys at
  frames and changes key values inline with live refresh.
- [**Event Leak Detector**](./Event-Leak-Detector.md) — audits serialized UnityEvent persistent listeners in open
  scenes, selected assets and prefabs for missing targets, missing methods, signature mismatches, duplicates and
  unresolved target types.
- [**Performance Diagnostics**](./Performance-Diagnostics.md) — editor lag diagnostics: live metrics, a main-thread
  stall monitor, and on-demand scene complexity and project asset scans.
- [**Script Browser**](./Script-Browser.md) — scans `.cs` scripts under `Assets/` and `Packages/` separately, with a
  folder tree, metadata and source search, and a details pane.
- [**Avatar Batch Uploader**](./Avatar-Batch-Uploader.md) — stores per-avatar upload metadata in the editor-only
  Avatar Upload Settings component, indexes avatar GameObjects placed in scenes with project tags, and batch
  uploads them for Windows, Android and iOS with automatic thumbnails, deferred retries, abort controls, crash
  recovery, progress and results.
- [**Preferences**](./Preferences.md) — language, accent colour, the general toggles, the package security rules
  entry, delete protection and the limits of both histories.

## Tools menu

- **Clear Shader Cache** — deletes Unity's compiled shader cache.
- **Force Clear Temp Files** — deletes the project's `Temp` folder; Unity rebuilds it.
- **Clear Empty Folder** — removes empty folders after a confirmation and a count.
- **Allow Async Compilation** — background shader compilation; the check mark shows the state.
- **Set Object and Tag** — switches the selection between normal and editor-only objects.
- **Discord SDK Initialize / Restart / Shutdown** — controls the optional editor rich presence.

## Assets menu

- **Asset Backup** — copies the selected assets to a timestamped backup folder.
- **Asset GUID Copy** — copies the GUIDs of the selected assets.
- **Delete Selected** — deletes through the confirmation dialog and records the paths in the delete history.

## Create menu

- **Texture Container** and **Mask Texture Container** create `.ykytexcontainer` / `.ykymaskcontainer` assets under
  `Assets > Create > YKYToolkit`.

## Animator parameter curves

`Animator Parameter Curves` is available under `Tools > YKYToolkit`, `Assets > YKYToolkit` and the Animation window tab
context menu (`YKY Toolkit > Animator Parameter Curves...`).

## GameObject and component menu

- **Set Object and Tag** — deactivates the object and tags it `EditorOnly`, remembering the previous tag and active
  state; running it again restores both.
- **Copy All Components** / **Paste All Components** — moves every component of one object to another.
- **Paste All Components With Transform** — the same, and the transform as well.
- **Copy Transform Tree** / **Paste Transform Tree** — a whole hierarchy with its transforms and components.
- **Convert Unity Constraint To VRC Constraint** / **Convert VRC Constraint To Unity Constraint** — swaps the two
  constraint types while keeping the settings.
- **Delete Selected** — the same delete action as in the Assets menu.

## Transform inspector

The default Transform inspector is replaced by an enhanced one:

- **Local Space** and **World Space** cards, each with position, rotation and scale.
- Arithmetic in every field: `2 + 3`, `10 / 4`, `1.5 * 2`; the result is applied to every selected object.
- Expression suggestions while typing, with `↑`/`↓`, Enter and Tab.
- Copy, paste, random and reset for a whole card and for a single property.
- A link button on the scale that toggles constrained proportions.
- Alignment: a reference mode (pivot, bottom, centre), **Align to Parent**, **Align to Ground** by raycast, and
  **Clear Parent**.
- **Transform Lock**, which disables the whole inspector for that object.
- **Hierarchy Path** with a copy button.
- **Decimal places** for position, rotation and scale (`-1` turns rounding off).
- **Default UI**, which unfolds Unity's own inspector for prefab overrides.
- Multi-object editing with a shared value and `—` for differences, and every change goes through `Undo`.

## Project window

- Imported assets are painted with the highlight colour for a moment and fade out.
- Each file extension can have its own colour, shown as a frame in the icon view and as an underline in the list
  view.
- Folders that received files are highlighted too.
- Folders can have a custom icon stored inside the folder as `FolderIcon.asset` and `FolderIcon.<ext>`; see
  [Folder Icons](./Folder-Icons.md).


## Editor behaviour

- **Package import window**: opening a `.unitypackage` uses the [Package Import window](./Package-Import.md) with
  previews and a static [Package Security Rules](./Package-Security-Rules.md) scan; High/Critical findings block import
  unless explicitly overridden. Toggle it in [Preferences](./Preferences.md) to restore Unity's dialog.
- **Delete protection**: `Assets` and `Packages` always refuse deletion, and extra directories can be added in
  [Preferences](./Preferences.md).
- **Delete confirmation**: the dialog lists what will be removed and can be turned off.
- **Background shader compilation** can be toggled from the menu or from Preferences.
- **Discord rich presence** shows the project and the current scene, and can be turned off completely.
- **Translated windows**: English, Japanese, Simplified Chinese and Traditional Chinese, switched in Preferences.
- **Accent colour**: one colour for section titles, highlights and buttons across every window and the Transform
  inspector.
