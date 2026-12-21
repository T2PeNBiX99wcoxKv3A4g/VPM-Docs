# Tools

Small actions that are otherwise several menu levels away.

## Maintenance

| Menu                                                                                          | What it does                                                                                              |
|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Tools &gt; YKYToolkit &gt; Clear Shader Cache                                                 | Deletes Unity's compiled shader cache.                                                                    |
| Tools &gt; YKYToolkit &gt; Force Clear Temp Files                                             | Deletes the project's `Temp` folder (Unity rebuilds it).                                                  |
| Tools &gt; YKYToolkit &gt; Clear Empty Folder                                                 | Removes empty folders from the project.                                                                   |
| Tools &gt; YKYToolkit &gt; Allow Async Compilation                                            | Toggles background shader compilation; the check mark shows the current state.                             |
| Assets &gt; YKYToolkit &gt; Asset Backup                                                      | Copies the selected assets to a timestamped backup folder.                                                |
| Assets &gt; YKYToolkit &gt; Asset GUID Copy                                                   | Copies the GUID of the selected assets to the clipboard.                                                  |
| Assets &gt; YKYToolkit &gt; Delete Selected / GameObject &gt; YKYToolkit &gt; Delete Selected | Deletes the selection and records it in the delete history; protected directories are refused, not deleted. |

## Objects

**Set Object and Tag** (GameObject and Tools menu) switches the selection between normal and editor-only objects: an
active object is deactivated and tagged `EditorOnly`, remembering its previous tag and active state, and running the
command again on the inactive object restores both.

## Components

| Menu                                       | What it does                                                           |
|--------------------------------------------|------------------------------------------------------------------------|
| Copy All Components                        | Copies every component of the selected object.                         |
| Paste All Components                       | Pastes them onto another object.                                       |
| Paste All Components With Transform        | The same, and also applies the copied transform.                       |
| Copy Transform Tree / Paste Transform Tree | Copies or pastes a whole hierarchy with its transforms and components. |

The copied data goes through the clipboard, so it can move between scenes and prefabs.

## Constraints

| Menu                                       | What it does                                            |
|--------------------------------------------|---------------------------------------------------------|
| Convert Unity Constraint To VRC Constraint | Replaces Unity constraints with the VRChat equivalents. |
| Convert VRC Constraint To Unity Constraint | The reverse, for prototyping outside VRChat.            |

Both actions are undoable and keep the constraint settings.

## Unity Resource Monitor

**Tools &gt; YKYToolkit &gt; Unity Resource Monitor** shows the editor process live, refreshed every 100 ms: CPU usage,
managed heap used, reserved memory, allocated memory, graphics memory, free reserved memory and the temp allocator.
Each counter shows the current value and the tooltip explains what it measures. Keep it open while testing.

![Unity Resource Monitor window](/yky-toolkit/resource-monitor.png)

## Discord Rich Presence

The Discord SDK actions (**Initialize / Restart / Shutdown**) control the optional editor rich presence: the editor
status shows the project and the current scene. The SDK is shipped editor-only and never enters a build, and
**Enable Discord Rich Presence** in [Preferences](./Preferences.md) turns the connection off entirely.

## Event Leak Detector

**Tools &gt; YKYToolkit &gt; Event Leak Detector** scans serialized `UnityEvent` persistent calls in open scenes, selected
assets and project prefabs for missing targets, missing methods, signature mismatches, duplicate listeners and
unresolved target types. See [Event Leak Detector](./Event-Leak-Detector.md).

## Performance Diagnostics

**Tools &gt; YKYToolkit &gt; Performance Diagnostics** opens an editor window for diagnosing editor lag in large
projects. The **Overview** tab shows live metrics and a main-thread stall monitor, while **Scene Complexity** and
**Project Assets** scan open scenes and the project on demand with cancelable progress bars. See
[Performance Diagnostics](./Performance-Diagnostics.md).

## Script Browser

**Tools &gt; YKYToolkit &gt; Script Browser** scans `.cs` scripts under `Assets/` and `Packages/` separately, lets you
browse them in a folder tree and search across metadata and source code, and opens a script in the script editor. See
[Script Browser](./Script-Browser.md).

## Avatar Batch Uploader

**Tools &gt; YKYToolkit &gt; Avatar Batch Uploader** lists avatar GameObjects placed in scenes with the Avatar Upload
Settings component, filters them by project tag and search, and batch uploads them for Windows, Android and iOS with
automatic thumbnails, deferred retries, abort controls, crash recovery, progress, results and a copyable log. See
[Avatar Batch Uploader](./Avatar-Batch-Uploader.md).

## Asset tools

- [**Folder Icons**](./Folder-Icons.md): assign a custom Project-window icon stored inside a folder as `FolderIcon.asset` and `FolderIcon.<ext>`, import external images, and edit the icon from its custom Inspector.
- [**Texture Containers**](./Texture-Containers.md): create `.ykytexcontainer` and `.ykymaskcontainer` assets that generate a `Texture2D` from layers or packed mask channels, with the full texture option set and platform overrides.
- [**Animator Parameter Curves**](./Animator-Parameter-Curves.md): edit root Animator parameter curves, add or update keys at a frame, and change key values inline.

## Settings

- **Tools &gt; YKYToolkit &gt; Preferences** holds the language, the accent colour, the general toggles (including the
  [Package Import](./Package-Import.md) window switch), the [Package Security Rules](./Package-Security-Rules.md)
  shortcut, delete protection and the limits of the histories. See [Preferences](./Preferences.md).
- **Tools &gt; YKYToolkit &gt; Package Security Rules** opens the rule manager for global remote rule links and
  project rules. See [Package Security Rules](./Package-Security-Rules.md).
- **Tools &gt; YKYToolkit &gt; Import Watcher Settings** opens the import highlight settings on their own. See
  [Import Watcher](./Import-Watcher.md).
