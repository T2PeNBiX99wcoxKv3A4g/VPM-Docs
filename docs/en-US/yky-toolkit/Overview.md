# Overview

YKY Toolkit is a set of editor windows and context menu actions for everyday Unity work: installing packages,
watching imports, monitoring memory, cleaning caches and editing transforms.

Everything lives under **Tools &gt; YKYToolkit**, with context actions under **GameObject &gt; YKYToolkit**, **Assets
&gt;
YKYToolkit** and the component context menu. [Features](./Features.md) lists all of them in one place.

## What is included

| Window                                          | What it does                                                                            |
|-------------------------------------------------|-----------------------------------------------------------------------------------------|
| [UPM Installer](./UPM-Installer.md)             | Install, remove and update UPM packages, and keep reusable package lists.               |
| [Package Import](./Package-Import.md)           | Replaces Unity's Import Unity Package dialog with previews and a static security scan.  |
| [Package Security Rules](./Package-Security-Rules.md) | JSON rules behind the import security scan, with project rules and global remote links. |
| [Import Watcher](./Import-Watcher.md)           | Records what was imported, when and from where, and highlights new assets per extension. |
| [Folder Icons](./Folder-Icons.md)               | Assigns per-folder icons stored inside the folder as `FolderIcon.asset` and texture.     |
| [Texture Containers](./Texture-Containers.md)   | Generates `Texture2D` assets from composited layers or packed mask channels.             |
| [Animator Parameter Curves](./Animator-Parameter-Curves.md) | Edits root Animator parameter curves, keys and values directly.              |
| [Event Leak Detector](./Event-Leak-Detector.md) | Finds missing, stale, mismatched and duplicate UnityEvent persistent listeners. |
| [Performance Diagnostics](./Performance-Diagnostics.md) | Live editor metrics, main-thread stall monitoring, and scene and project asset scans. |
| [Script Browser](./Script-Browser.md)           | Browsable, searchable view of C# scripts in Assets and Packages.                       |
| [Avatar Batch Uploader](./Avatar-Batch-Uploader.md) | Stores avatar upload metadata, indexes avatar GameObjects placed in scenes, and batch uploads them for Windows, Android and iOS. |
| Delete History                                  | Lists deleted and recreated assets for the session.                                     |
| Unity Resource Monitor                          | Live memory and CPU counters for the editor process.                                     |
| [Tools](./Tools.md)                             | Cache cleanup, asset backup, GUID copy, constraint conversion and component copy/paste. |
| [Transform Inspector](./Transform-Inspector.md) | The enhanced transform inspector with expressions, alignment, clipboard and a lock.      |
| Transform Expression Help                       | The cheat sheet for the expression syntax, with search and copyable examples.           |
| [Preferences](./Preferences.md)                 | Language, accent colour, delete protection, package import toggle, rules entry and the limits of the histories. |

The window text is translated; the language picker is the first card of the [Preferences](./Preferences.md) page.

## Dependencies

| Package                         | Why                                                   |
|---------------------------------|-------------------------------------------------------|
| `io.github.ykysnk.utils`        | Inspector base class, GUI helpers and the UPM client. |
| `io.github.ykysnk.localization` | The editor strings; the windows are translated.       |

Both are VPM dependencies and are resolved automatically. The VRChat Avatars SDK (`com.vrchat.avatars`) is optional and
is only required by the [Avatar Batch Uploader](./Avatar-Batch-Uploader.md); it is not installed automatically.
`jp.lilxyzw.editortoolbox` is optional and not required for `.unitypackage` importing: the toolkit replaces Unity's
Import Unity Package dialog with its own [Package Import window](./Package-Import.md), which can be turned off in
[Preferences](./Preferences.md) to restore Unity's dialog. The CC0 VRChat component icons provided by lilxyzw are
bundled with the toolkit, so icon replacement and the [Component Icons](./Preferences.md) mapping work without it.
