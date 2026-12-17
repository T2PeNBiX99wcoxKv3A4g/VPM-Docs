# Installation

Add `io.github.ykysnk.yky-toolkit` with ALCOM, the VPM CLI, or by adding the repository to the project. The package
depends on `io.github.ykysnk.utils` and `io.github.ykysnk.localization`, which VPM installs with it.

## After installing

The windows appear under **Tools &gt; YKYToolkit**:

- UPM Installer
- Import Watcher and Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Folder Icon
- Preferences
- Clear Shader Cache, Force Clear Temp Files, Clear Empty Folder, Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

Context actions are added to **GameObject &gt; YKYToolkit**, **Assets &gt; YKYToolkit** and the component menu, and **Assets &gt; Create &gt; YKYToolkit** adds Texture Container and Mask Texture Container assets. See [Folder Icons](./Folder-Icons.md), [Texture Containers](./Texture-Containers.md) and [Animator Parameter Curves](./Animator-Parameter-Curves.md).

## Optional: lilEditorToolbox

When `jp.lilxyzw.editortoolbox` is installed, the toolkit imports `.unitypackage` files through it and the General
preferences toggle can replace Inspector component icons with its CC0 VRChat icons. Without it the toolkit falls back
to Unity's own importer, that toggle is hidden, and the Component Icons mapping list still works.
