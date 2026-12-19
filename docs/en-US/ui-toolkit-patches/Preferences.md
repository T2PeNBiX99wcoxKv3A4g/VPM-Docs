# Preferences

Open **Edit &gt; Preferences &gt; UI Toolkit Patches** on Windows or **Unity &gt; Preferences &gt; UI Toolkit Patches** on macOS.

![UI Toolkit Patches preferences](/ui-toolkit-patches/preferences.png)

## Override toggles

| Setting | Default | Effect |
| --- | --- | --- |
| Override Animator State Machine Inspector | On | Shows the [UI Toolkit Animator State Machine Inspector](./Animator-State-Machine-Inspector.md). Turn off to use Unity's native inspector. |
| Override Prefab Overrides Window | On | Shows the [UI Toolkit Prefab Overrides Window](./Prefab-Overrides-Window.md) and [Prefab Comparison](./Prefab-Comparison.md). Turn off to use Unity's native windows. |

Each toggle is checked when the corresponding editor is drawn, so changing it takes effect the next time that editor is opened or refreshed.

## Language

The language selector changes the language used by the package's menu entries and preference labels. The available languages are:

- English (`en-US`)
- Japanese (`ja-JP`)
- Simplified Chinese (`zh-CN`)
- Traditional Chinese (`zh-TW`)

The choice is stored per user in `EditorPrefs` alongside the toggle values:

| Key | Type | Default |
| --- | --- | --- |
| `io.github.ykysnk.ui-toolkit-patches.override-state-machine-inspector` | bool | `true` |
| `io.github.ykysnk.ui-toolkit-patches.override-prefab-overrides-window` | bool | `true` |

The selected language is stored by `io.github.ykysnk.localization` under the package's localization id.
