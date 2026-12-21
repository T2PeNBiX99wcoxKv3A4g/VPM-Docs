# Installation

Add `io.github.ykysnk.yky-toolkit` with ALCOM, the VPM CLI, or by adding the repository to the project. The package
depends on `io.github.ykysnk.utils` and `io.github.ykysnk.localization`, which VPM installs with it.

## After installing

The windows appear under **Tools &gt; YKYToolkit**:

- UPM Installer
- Package Security Rules
- Import Watcher and Import Watcher Settings
- Delete History
- Unity Resource Monitor
- Transform Expression Help
- Animator Parameter Curves
- Event Leak Detector
- Performance Diagnostics
- Script Browser
- Avatar Batch Uploader (requires the VRChat Avatars SDK)
- Folder Icon
- Preferences
- Clear Shader Cache, Force Clear Temp Files, Clear Empty Folder, Allow Async Compilation
- Discord SDK Initialize / Restart / Shutdown

Importing a `.unitypackage` also opens the toolkit's [Package Import window](./Package-Import.md) instead of Unity's
Import Unity Package dialog; it includes previews and a static security check driven by
[Package Security Rules](./Package-Security-Rules.md). Turn off **Use YKY Toolkit package import window** in
[Preferences](./Preferences.md) to restore Unity's dialog.

Context actions are added to **GameObject &gt; YKYToolkit**, **Assets &gt; YKYToolkit** and the component menu, and **Assets &gt; Create &gt; YKYToolkit** adds Texture Container and Mask Texture Container assets. See [Folder Icons](./Folder-Icons.md), [Texture Containers](./Texture-Containers.md) and [Animator Parameter Curves](./Animator-Parameter-Curves.md).

The [Avatar Batch Uploader](./Avatar-Batch-Uploader.md) is available only when the VRChat Avatars SDK (`com.vrchat.avatars`) is installed; the toolkit does not depend on it and works without it.

## Optional: lilEditorToolbox

`jp.lilxyzw.editortoolbox` is optional. The toolkit's [Package Import window](./Package-Import.md), the VRChat component
icons and the [Component Icons](./Preferences.md) mapping all work without it; the package import replacement can be
toggled in [Preferences](./Preferences.md).
