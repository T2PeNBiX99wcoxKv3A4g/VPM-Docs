# Installation

The package is distributed as a VPM package: `io.github.ykysnk.localization`. Add it with ALCOM, the VPM CLI, or by
adding the repository to the VPM listing of the project.

It depends on `io.github.ykysnk.utils`, which VPM resolves automatically.

## Create the language assets

1. Create an asset with **Assets &gt; Create &gt; Localization &gt; Basic Localization**.
2. Set **Localization ID** to the id the package uses, for example `io.github.ykysnk.localization`.
3. Name the file after the language id: `en-US`, `ja-JP`, `zh-Hant`, ...
4. Fill **Display Name** with the name the language picker shows, for example `English` or `日本語`.

Every language of the same package uses the same id and lives next to the other assets, usually in an
`Editor/Localization` folder.

> The file name is the language id. Renaming the asset changes which language it represents, so keep it stable.

## Add translations

In the inspector, press **+** in the translation list and fill in the fields below. The inspector is translated by
this package, so the labels you see follow the selected language; the field names are the ones in `BasicTranslate`.

| Field           | Meaning                                                         |
|-----------------|-----------------------------------------------------------------|
| `key`           | The key the code looks up, for example `label.my_window.title`. |
| `translate`     | The text shown for this language.                               |
| `useTooltip`    | Whether this entry also stores a tooltip.                       |
| `tooltipSuffix` | Suffix of the tooltip key, `:tooltip` by default.               |
| `tooltip`       | The tooltip text.                                               |

The `en-US` asset should contain every package-specific key: it is the fallback for the other languages and the
source text for `unity:` entries. Shared UI keys do not have to be copied into every package; see the bundled common
assets below.

## Shared common strings

The Localization package itself ships four `io.github.ykysnk.localization.common` assets. Lookups fall back to them
after the package's own assets, using the calling package's selected (or auto-resolved) language and then `en-US`.
They carry `label.language`, `label.language_auto` and the `label.common.*` messages (OK, Cancel, Apply, Save, Copy,
Paste, Loading..., and more). Do not create per-package `.common` ids; packages can override any common key by adding
it to their own assets.

## Connect the package

In the editor assembly of the package that wants translations, declare the id once:

```csharp
using io.github.ykysnk.Localization.Editor;

[assembly: LocalizationPackage("com.example.my-package")]
```

Then localize the UI before binding it:

```csharp
var tree = uxml.CloneTree();
tree.UILocalize();          // replaces keys and keeps them up to date
tree.Bind(serializedObject);
rootVisualElement.Add(tree);
```

Keys are written in the UXML attributes, so nothing else is needed:

```xml
<ui:Label text="label.my_window.title"/>
<ui:Button text="label.my_window.apply"/>
```

## Import and export

The **Format conversion** foldout exports the asset as JSON or PO next to the asset and can import both back. Import
merges by key and never deletes entries, so it is safe to run over a file produced by a translation tool. Both
importers accept files with or without a UTF-8 BOM.

```json
{
  "label.my_window.title": "My window",
  "label.my_window.title:tooltip": "Opens the window"
}
```
