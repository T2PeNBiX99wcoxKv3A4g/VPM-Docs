# MAEX Extra Data - With Shape Key

**Add Component &gt; Modular Avatar EX &gt; Reference Extra Datas &gt; MAEX Extra Data - With Shape Key**

![MAEX Extra Data - With Shape Key inspector](/modular-avatar-extensions/extra-data-with-shape-key.png)

This component stores shape key values for **MAEX Icon Generator Of Reference**. It has one reorderable list, **Shape Key Values**, where each entry is a `ShapeKeyValueReference`:

- **Reference** — an `AvatarObjectReference` to the object whose blend shape should be set.
- **Shape Key Name** — dropdown of the blend shape names read from the `SkinnedMeshRenderer` on the referenced object. The dropdown is disabled when the reference does not resolve to a renderer with blend shapes, shows a red **Empty** when there are no shapes, and shows a stored name in red when the mesh no longer contains that shape.
- **Value** — blend shape weight applied to the renderer clone before rendering. Only positive values are applied.

Entries are only used when the referenced object is also listed in the owning generator's **Object References** list.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Icon Generator](./Icon-Generator.md)
