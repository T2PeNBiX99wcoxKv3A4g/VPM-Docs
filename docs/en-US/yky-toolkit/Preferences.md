# Preferences

**Tools &gt; YKYToolkit &gt; Preferences** opens the toolkit settings, which also live under **Edit &gt; Preferences &gt;
YKY Toolkit**. They are stored per user in `EditorPrefs`, so they follow the Unity installation rather than the project
and are not committed.

![Preferences - YKY Toolkit](/yky-toolkit/preferences.png)

## Language

The picker at the top switches the language of the toolkit windows: English, Japanese, Simplified Chinese or Traditional
Chinese. The text inside every window follows it immediately; the menu paths under **Tools &gt; YKYToolkit** stay in
English.

## Appearance

| Setting      | Effect                                                                                               |
|--------------|------------------------------------------------------------------------------------------------------|
| Accent Color | Colour of section titles, highlights and buttons across the toolkit and the Transform inspector.      |

The reset button in the section header restores the shipped accent colour.

## General

| Setting                            | Effect                                                                                     |
|------------------------------------|--------------------------------------------------------------------------------------------|
| Allow Async Compilation            | Lets Unity compile shaders in the background while the editor keeps running. On by default. |
| Warning Window for Delete Selected | Shows the confirmation dialog before **Delete Selected** removes assets.                    |
| Enable Discord Rich Presence       | Shows the project and the current scene in the Discord status. On by default.               |
| Enhanced Transform Inspector       | Replaces Unity's Transform inspector with the enhanced one. See [Transform Inspector](./Transform-Inspector.md). |
| Replace VRChat component icons | Replaces Inspector component icons using bundled CC0 VRChat icons provided by lilxyzw (from lilEditorToolbox). On by default. When enabled, also disables lilEditorToolbox's duplicate icon patch if that package is installed. |
| Use YKY Toolkit package import window | Replaces Unity's Import Unity Package dialog with the UI Toolkit window with asset previews and the static security scan. On by default; turn off to restore Unity's dialog. See [Package Import](./Package-Import.md). |
| Show package import hierarchy lines | Draws folder hierarchy guide lines in the package import tree. On by default. |

The reset button restores all toggles and clears the Component Icons list below.

## Package Security Rules

The **Package Security Rules** card is an entry to the [Package Security Rules](./Package-Security-Rules.md) window:
press **Open Rules Window** to manage global remote rule links and the rules active in this project. The card's hint
notes that all JSON files under `UserSettings/YKYToolkit/SecurityRules` are loaded.

## Component Icons

**Component Icons** replaces the icon Unity shows for a component type. Each row in **Icon replacements** pairs a full type
name (for example `UnityEngine.Camera`) with a project `Texture2D`; the tooltips on the type and texture fields explain
the expected format. Derived components inherit a mapping unless they have their own row.

- Entries here override the bundled VRChat component icons (CC0 icons provided by lilxyzw). The whole feature, including
  this list and the toggle in **General**, works without lilEditorToolbox installed.
- Mappings are stored in `EditorPrefs` by the icon's asset GUID, so moving the texture within the project keeps the
  mapping working.
- The list footer adds and removes entries (removing all selected rows at once) and its reset button clears the list.
  Right-click a row to copy the type name or remove that entry.
- The reset button in **General** also clears this list.

## Delete protection

`Assets` and `Packages` are always protected. **Extra protected directories** adds more: press `+`, type a path, and the
delete action refuses any selection that contains it, listing the blocked directories instead of deleting.

The footer of the list adds and removes entries, and its reset button clears the extra directories.

## Delete History

| Setting     | Effect                                                    |
|-------------|-----------------------------------------------------------|
| Max Records | How many deleted assets the delete history keeps (1–1000). |

## Import Watcher

| Setting                              | Effect                                                                |
|--------------------------------------|-----------------------------------------------------------------------|
| Highlight Color                      | Colour painted over an imported asset in the Project window.          |
| Highlight Duration                   | How long the highlight stays, in milliseconds (up to 500).            |
| Max History Sessions                 | How many editor sessions the import history keeps (1–1000).           |
| Highlight colors for file extensions | Per-extension colours used by the highlight, with a count and reset.  |

These are the same values as **Tools &gt; YKYToolkit &gt; Import Watcher Settings**; the reset button restores them. See
[Import Watcher](./Import-Watcher.md) for what the highlight does.

## Not in this page

The Transform inspector keeps its own per-object values: **Transform Lock** and the decimal places are stored in a hidden
component on the object, not here. See [Transform Inspector](./Transform-Inspector.md).
