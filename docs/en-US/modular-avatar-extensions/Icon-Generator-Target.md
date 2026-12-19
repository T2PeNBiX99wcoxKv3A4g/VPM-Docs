# MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

This is an editor-only helper that assigns the icon produced by another generator to the Menu Item on its own GameObject. It does not render anything and has no settings card of its own.

| Field | Description |
| --- | --- |
| **Icon Generator** | The source generator. Accepts either `MAEX Icon Generator` or `MAEX Icon Generator Of Reference`. |

The component requires a **Modular Avatar Menu Item** on the same GameObject; otherwise the inspector shows **"The "MA Menu Item" component was not found."** While the object is active in a scene, the editor copies the source generator's current **Icon** texture to this object's Menu Item **PortableControl.Icon** whenever the two differ. This lets one generated icon be shared by several menu entries without duplicating the generator; the copied assignment is saved on the Menu Item.

![MAEX Icon Generator Target inspector](/modular-avatar-extensions/icon-generator-target.png)

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [MAEX Icon Generator](./Icon-Generator.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md)
