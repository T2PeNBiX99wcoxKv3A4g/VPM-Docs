# Installation

The package is `io.github.ykysnk.ui-toolkit-patches`, distributed through the repository at <https://t2penbix99wcoxkv3a4g.github.io/VPM.UIToolkitPatches/>.

Add the repository to ALCOM or the VPM CLI, then install **UI Toolkit Patches**. Its VPM dependencies, `io.github.ykysnk.utils` and `io.github.ykysnk.localization`, are installed automatically. Unity 2022.3 or newer is required.

## After installing

The package is enabled automatically and does not add a menu item to open. Its views appear wherever the patched Unity editors are used:

- Select an `AnimatorStateMachine` to see the [Animator State Machine Inspector](./Animator-State-Machine-Inspector.md).
- Open a Prefab instance's overrides to see the [Prefab Overrides Window](./Prefab-Overrides-Window.md) and [Prefab Comparison](./Prefab-Comparison.md).
- Turn on **Rewrite Project Browser (Trial)** in [Preferences](./Preferences.md) to use the [Project Browser](./Project-Browser.md).
- Turn on **Rewrite Console Window** in Preferences to use the [Console Window](./Console-Window.md).
- Turn on **Use UI Toolkit Context Menus** or **Override Native Unity Dialogs** for [Context Menus & Dialogs](./Context-Menus.md).
- Open **Edit &gt; Preferences &gt; UI Toolkit Patches** on Windows or **Unity &gt; Preferences &gt; UI Toolkit Patches** on macOS to change all [Preferences](./Preferences.md).

The Animator and Prefab overrides are enabled by default. The Project Browser, Console, context menu and dialog replacements are off by default.

## Updating

Update the package from your VPM client as usual. The installed views follow the version selected by VPM; the package does not create project assets.
