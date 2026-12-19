# MAEX Change Material In Build (deprecated)

![MAEX Change Material In Build inspector](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** is deprecated and hidden from the Add Component menu. Use Modular Avatar's **MA Material Swap** (`ModularAvatarMaterialSwap`) instead: it is a reactive component, so it works with Modular Avatar's reactive object system and can be controlled by Modular Avatar toggles.

The Inspector shows a **Deprecated component** notice at the top with a **Replace with MA Material Swap** button. The notice and button are built from the package's reusable `MaexDeprecationNotice` UI element. Clicking the button replaces each selected component with a `ModularAvatarMaterialSwap` on the same GameObject and removes the deprecated component in one undo group:

- **Root** is set to an `AvatarObjectReference` pointing at the same GameObject, so the swap only applies to that object and its children.
- **Swaps** gets one entry per replaced slot, mapping the material currently assigned to that slot (`From`) to the replacement material (`To`).
- **Quick Swap Mode** is set to **None**.

The button is disabled when the component has no `Renderer` on its GameObject, because there is no slot material to use as `From`.

`ModularAvatarMaterialSwap` matches materials by asset reference rather than by slot index: every slot (and child renderer under **Root**) that uses the same `From` material receives the same `To` material. If the same material appears in several slots that need different replacements, or only one slot or object should change, adjust the generated swap after replacing; Modular Avatar's **MA Material Setter** can target a specific renderer slot with `MaterialIndex`.

Existing components keep working for backwards compatibility.

The Inspector shows a reorderable list of material changes (`MaterialChangeData` entries) with add and remove buttons at the bottom. Each entry has two rows:

- **Slot picker**: a dropdown listing the material slots of the target `Renderer`, formatted as `Element 0: <material name>` (or `Element 0: Empty` for a slot with no material). The closed field shows the selected slot as `Element 0`. Choosing a slot also fills the preview field next to it with the material currently in that slot. The underlying data stores the slot index (`MaterialIndex`).
- **Set Material To**: an Object field for the replacement `Material` asset (scene objects are not allowed). This is stored as the entry's `Material`.
- Between them, a read-only Object field shows the material currently assigned to the selected slot as a preview.

If no `Renderer` is found on the same object, each entry shows the warning **Renderer is not assigned or found in the target component.** The component keeps a cached `Renderer` reference that is refreshed when the component is validated. In a prefab override comparison, where the custom UI is not available, each entry falls back to its plain stored slot index and material fields.

## Legacy build pass

`ChangeMaterialInBuildPass` applies the changes during the MAEX plugin's **Generating** phase (the plugin runs on all platforms; this phase is before Modular Avatar's **Transforming** phase):

- It finds every `ModularAvatarExtensionsChangeMaterialInBuild` in the avatar hierarchy, including inactive objects, and logs how many it found.
- For each component it gets the `Renderer` on the same GameObject with `GetComponent<Renderer>()`. If there is none, it reports a non-fatal error and skips that component:
  - **Renderer Not Found**: "The change material in build component has no renderer on its object." The hint is "Put the component on the object that has the renderer you want to change."
- It reads the renderer's `sharedMaterials` once and deduplicates the entries by slot index, comparing `MaterialChangeData` by `MaterialIndex` only. When the list has more than one entry for the same slot, only the first entry for that slot is used.
- An entry whose index is below `0` or at or beyond the number of material slots is reported as a non-fatal error. Only the first invalid entry is reported, and valid entries are still applied:
  - **Material Index Out Of Range**: "Material index {0} is out of range: the renderer has {1} material slots." with `{0}` filled by the index and `{1}` by the slot count. The hint is "Pick a slot the renderer has, or add the material to it first."
- Each valid entry writes its replacement material into the shared material array at the entry's index. An entry left with no replacement material clears that slot to no material. The updated array is written back with `renderer.sharedMaterials`, so the built avatar's renderer uses the replacements; the project's source assets and the scene renderer outside the build are not modified.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
