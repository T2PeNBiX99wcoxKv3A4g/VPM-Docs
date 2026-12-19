# Icon Generator

The icon generator components render preview icons for Modular Avatar menus. Instead of drawing or capturing an icon by hand, you point a generator at the Modular Avatar components that describe what a menu item shows, and the package renders that object (or set of objects) to a transparent PNG and assigns it to the item's **Icon** field.

Icons are generated in the editor while you work and stored as project assets, so they are available in the editor, in prefab previews and in the avatar build:

- **MAEX Icon Generator** reads a Modular Avatar Menu Item, Object Toggle and Shape Changer on the same object.
- **MAEX Icon Generator Of Reference** renders any objects referenced from a list, with optional shape key values from the **MAEX Extra Data - With Shape Key** component.
- **MAEX Icon Generator Target** is a small helper that copies an already generated icon to another Menu Item.

The icon rendering path is based on [One Click Inventory](https://github.com/weasel-club/OneClickInventory) (MIT); its license is included with the package as `LICENSE-One-Click-Inventory`.

![MAEX Icon Generator inspector](/modular-avatar-extensions/icon-generator.png)

## Common inspector

The three icon generator inspectors share the same settings card.

| Field | Description |
| --- | --- |
| **Icon** | Read-only preview of the generated `Texture2D`. |
| **Preset** | Optional `Preset` for the `TextureImporter` of generated icons. Only a preset whose target type is `TextureImporter` is accepted. The selected preset is remembered per project in editor preferences and used by every generator. |
| **Width** | Width of the generated icon after scaling. Default `256`. |
| **Height** | Height of the generated icon after scaling. Default `256`. |
| **Generate Icon** | Forces an immediate re-render using the current settings. Disabled when this component is not the active generator on its GameObject. |
| **Add Reference Extra Data...** | Dropdown that adds an `IExtraData` component to this GameObject. In this package the only entry is **MAEX Extra Data - With Shape Key**. |

When an icon is generated, the PNG's `TextureImporter` is set to **Alpha Is Transparency** with **Alpha Source** from input, then the selected preset (if any) is applied and the importer is reimported.

The generated icon is stored in `Assets/ModularAvatarExtensionsIconGenerator/` as two files that share a 40-character SHA-1 hash name:

```
Assets/ModularAvatarExtensionsIconGenerator/
  <hash>.png      Generated icon texture
  <hash>.asset    ModularAvatarExtensionsIcon (stores iconNameWithLastTime)
```

The hash is computed from the referenced objects, their meshes, the asset GUIDs of their FBX and materials, and the shape key paths, names and values. Because the hash does not include names, two generators that render the same thing share one icon file. The `.asset` stores a second hash of the same inputs that includes asset file modification times (`iconNameWithLastTime`), so editing an FBX or material triggers a fresh render, while moving the component in the scene does not.

Selecting a `ModularAvatarExtensionsIcon` asset shows its stored `iconNameWithLastTime` hash and the matching PNG preview. Its inspector help reads "This file stores the icon hash values."

## Icon generation workflow

1. Place the Modular Avatar components that describe the menu item (or the objects you want to draw) on the avatar. Add **MAEX Icon Generator** or **MAEX Icon Generator Of Reference** to the same GameObject as the Modular Avatar Menu Item.
2. Set **Width**, **Height** and, if wanted, a **Preset**.
3. The package detects the change and renders the icon in the background: it clones the referenced objects into a temporary object, activates them, applies shape key values to Skinned Mesh Renderers, renders them with a temporary camera on layer 21 against a transparent background, trims the transparent border and scales the result to the target size.
4. The new PNG is written to the generated icon folder and assigned to the Menu Item's **PortableControl.Icon** field (recorded as an undoable "Change Icon" action), and the generator's **Icon** field updates.
5. When the avatar is built, the NDMF pass `io.github.ykysnk.ModularAvatarExtensions.IconGenerator` (Generating phase, display name "Modular Avatar Extensions Icon Generator") writes each generator's generated texture to the icon of the `ModularAvatarMenuItem` on its GameObject.

Automatic generation only runs in the editor in edit mode for generators in a scene; it is skipped while compiling, importing assets or entering play mode. A generator with no resolved objects, or whose objects have no meshes, produces no files. Changing only **Width** or **Height** does not alter the hash, so press **Generate Icon** to re-render at the new size.

## MAEX Icon Generator

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator**

This component derives its objects and shape keys from Modular Avatar components on the same GameObject:

| Source | What is drawn |
| --- | --- |
| **MA Menu Item** | Required on the same GameObject. Its `PortableControl.Icon` receives the generated icon. |
| **MA Object Toggle** | Required unless the Menu Item's control type is **SubMenu**. For a regular menu item, the toggle's **Objects** list is drawn. For a **SubMenu**, every `ModularAvatarObjectToggle` on child objects (including inactive ones) contributes its objects instead. |
| **MA Shape Changer** | Optional. Every shape whose object resolves is applied: its shape key name and value, or `100` for change types other than **Set**. |

An error box shows **"The "MA Menu Item" component was not found."** when there is no `ModularAvatarMenuItem` on the object. A second error box shows **"The "MA Object Toggle" component was not found."** when the Menu Item is not a **SubMenu** and there is no `ModularAvatarObjectToggle`. These are inspector notifications only; nothing is generated while the required components are missing.

## MAEX Icon Generator Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Of Reference**

![MAEX Icon Generator Of Reference inspector](/modular-avatar-extensions/icon-generator-of-reference.png)

This variant does not read an Object Toggle or Shape Changer. Instead it renders an explicit list of referenced objects and optional shape key values from extra data.

- **Object References** is a reorderable list of `AvatarObjectReference` entries. Each entry resolves relative to the component's object and can point at any object on the avatar. All resolved objects are rendered together.
- The component still needs a **Modular Avatar Menu Item** on the same GameObject; otherwise the inspector shows **"The "MA Menu Item" component was not found."** and the generated icon is not assigned to a menu item.
- **Add Reference Extra Data...** adds an extra data component on the same GameObject. **MAEX Extra Data - With Shape Key** is read by this generator: its `ShapeKeyValueReference` entries are applied to the rendered clones.

Only shape key entries whose **Reference** resolves to a GameObject in the **Object References** list, whose object has a `SkinnedMeshRenderer`, and whose **Shape Key Name** exists on that renderer's shared mesh are used. Values of `0` or less are ignored.

## MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

This is an editor-only helper that assigns the icon produced by another generator to the Menu Item on its own GameObject. It does not render anything and has no settings card of its own.

| Field | Description |
| --- | --- |
| **Icon Generator** | The source generator. Accepts either `MAEX Icon Generator` or `MAEX Icon Generator Of Reference`. |

The component requires a **Modular Avatar Menu Item** on the same GameObject; otherwise the inspector shows **"The "MA Menu Item" component was not found."** While the object is active in a scene, the editor copies the source generator's current **Icon** texture to this object's Menu Item **PortableControl.Icon** whenever the two differ. This lets one generated icon be shared by several menu entries without duplicating the generator; the copied assignment is saved on the Menu Item.

![MAEX Icon Generator Target inspector](/modular-avatar-extensions/icon-generator-target.png)

## Multiple generators on one object

`MAEX Icon Generator` and `MAEX Icon Generator Of Reference` can both be placed on the same GameObject (each type is limited to one per object). Only the first generator component on the object performs generation; the others show the info box **"This component is not the first component, icon generation is disabled."** and their **Generate Icon** button is disabled. The active generator combines the objects and shape key values from every generator component on the GameObject and shares the resulting icon texture and hash with them.

## MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key inspector](/modular-avatar-extensions/extra-data-with-shape-key.png)

This component stores shape key values for **MAEX Icon Generator Of Reference**. It has one reorderable list, **Shape Key Values**, where each entry is a `ShapeKeyValueReference`:

- **Reference** — an `AvatarObjectReference` to the object whose blend shape should be set.
- **Shape Key Name** — dropdown of the blend shape names read from the `SkinnedMeshRenderer` on the referenced object. The dropdown is disabled when the reference does not resolve to a renderer with blend shapes, shows a red **Empty** when there are no shapes, and shows a stored name in red when the mesh no longer contains that shape.
- **Value** — blend shape weight applied to the renderer clone before rendering. Only positive values are applied.

Entries are only used when the referenced object is also listed in the owning generator's **Object References** list.

## Tools menu

The package adds icon maintenance commands under **Tools &gt; Modular Avatar EX**:

| Command | Description |
| --- | --- |
| **Apply Preset To All Icons** | Applies the currently selected TextureImporter preset to every `*.png` in `Assets/ModularAvatarExtensionsIconGenerator`. Does nothing when no preset is selected. |
| **Force Generate All Icons In Scene** | Regenerates every generator in the open scenes with a cancellable progress bar. |
| **Clean Unused Icons** | Deletes generated icons that are not referenced by any generator in memory or by an `iconName` field in any scene or prefab of `Assets` and `Packages`. Requires **Project Settings &gt; Editor &gt; Asset Serialization** set to **Force Text**. |
| **Clean Empty Icons** | Deletes generated files that are unusable: names that are not a 40-character lowercase hex hash, completely transparent PNGs, missing PNG halves, or an orphaned `.asset` without its `.png`. |

Both clean-up commands ask for confirmation and delete the matching `.png` and `.asset` pair.

## Rendering details

The editor half of the components is shared by every generator. When it renders an icon it:

- Clones each referenced GameObject under a temporary hidden root and activates the clones, so inactive toggled objects still appear in the icon.
- Applies shape key weights to the cloned Skinned Mesh Renderers. Only valid shape indices with a weight above `0` are set.
- Moves the clones to layer `21`, which is the only layer the temporary camera's culling mask includes.
- Frames the combined renderer bounds with a temporary camera facing the objects, with a transparent background.
- Renders into a `2048 x 2048` RGBA render texture, reads the pixels, trims fully transparent borders, then scales the result to **Width** by **Height** and encodes it as PNG.
- Writes `<hash>.png` and `<hash>.asset`, updates `iconNameWithLastTime` on the asset, reimports the PNG with alpha transparency settings, applies the selected preset if its target is `TextureImporter`, and assigns the texture to the Menu Item.

Only the first generator on a GameObject performs this work. Other generator components on the same object copy the first generator's texture and icon name instead of rendering their own.

## Inspector warnings

| Message | Component | When it appears |
| --- | --- | --- |
| The "MA Menu Item" component was not found. | Icon Generator, Icon Generator Of Reference, Icon Generator Target | The GameObject has no `ModularAvatarMenuItem`. |
| The "MA Object Toggle" component was not found. | Icon Generator | The Menu Item is not a **SubMenu** and the GameObject has no `ModularAvatarObjectToggle`. |
| This component is not the first component, icon generation is disabled. | Icon Generator, Icon Generator Of Reference | Another generator component comes first on the GameObject. The **Generate Icon** button is disabled. |

The Menu Item and Object Toggle warnings are error boxes; the non-first notice is an info box. Warnings are display-only: the component still registers with the editor checker, but no valid objects are resolved until the missing components are added.

## Icon assets and hashing

`ModularAvatarExtensionsIcon` is a small `ScriptableObject` next to every generated PNG. It stores two pieces of state:

- The generator's `iconName`, the 40-character SHA-1 hash that names the PNG and the asset.
- `iconNameWithLastTime`, a second SHA-1 hash that also includes the last write time of each material asset and FBX file.

When an object or shape key changes, the generator computes a new hash and renders a new file; the old file is not removed automatically, which is what **Clean Unused Icons** is for. When only an FBX or material file was modified on disk, the plain hash stays the same but the timestamp hash changes, so the icon is rendered again to the same path. The timestamp hash is also what lets the generator notice edits made outside Unity.

At build time the NDMF pass does not render anything or read these hashes; it only copies each generator's already serialized `IconTexture` into the `PortableControl.Icon` of the `ModularAvatarMenuItem` on the same GameObject. Icon Generator Target entries are synced by the editor ticker while the object is active in a scene.

## Troubleshooting

- **No icon appears after adding the component.** Check the error boxes: the generator needs a `ModularAvatarMenuItem` on the same GameObject, and `MAEX Icon Generator` also needs a `ModularAvatarObjectToggle` unless the Menu Item is a **SubMenu**. Confirm the references resolve to objects that have renderers with meshes.
- **The icon stays unchanged after changing Width or Height.** Size is not part of the hash. Press **Generate Icon** to render the existing icon name again at the new size.
- **The icon stays unchanged after editing a model or material.** The timestamp hash should detect this on the next automatic check (every 2 to 10 seconds while the editor is idle). Press **Generate Icon** to force it, or use **Tools &gt; Modular Avatar EX &gt; Force Generate All Icons In Scene**.
- **A shape key value has no effect.** The referenced object in **MAEX Extra Data - With Shape Key** must also be listed in **Object References** of an `MAEX Icon Generator Of Reference` on the same GameObject, must use a `SkinnedMeshRenderer` that contains that blend shape, and must have a positive value.
- **The generated icon is assigned to the wrong entry.** `MAEX Icon Generator` and `MAEX Icon Generator Of Reference` write to the `ModularAvatarMenuItem` on their own GameObject. Use **MAEX Icon Generator Target** with the generator's **Icon Generator** field to copy the same icon to another Menu Item.
- **Clean Unused Icons refuses to run.** Set **Project Settings &gt; Editor &gt; Asset Serialization** to **Force Text**; the command scans serialized scene and prefab files to find `iconName` references.

## Requirements and limits

- Modular Avatar (`nadena.dev.modular-avatar`) supplies the Menu Item, Object Toggle and Shape Changer components and the NDMF build pipeline the icon pass runs in.
- Generation is editor-only; the PNG is already generated and assigned before the build. At build time the pass only writes the generator's serialized texture reference into the menu item.
- Generating and automatic checks only apply to scene objects, not prefab assets outside a scene. Prefab instances placed in a scene work normally.
- An icon only exists after a successful generation: a generator that resolves no objects, or only objects with no mesh, writes nothing and leaves the Menu Item icon unchanged.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Avatar and Rendering](./Avatar-and-Rendering.md)
