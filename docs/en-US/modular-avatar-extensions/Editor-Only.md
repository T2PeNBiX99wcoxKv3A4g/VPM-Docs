# Editor Only

**MAEX Editor Only** marks an editor helper object and removes its bone proxies and constraints from the build.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Editor Only**.

![MAEX Editor Only inspector](/modular-avatar-extensions/editor-only.png)

The component has no fields, only an info box: *This object will be marked as Editor-only, and all bone proxies and
constraints will be removed. If you want this object to be removed during the build, change its tag to
'EditorOnly'.*

**Build behavior**

`EditorOnlyPass` runs in the **Generating** phase before Modular Avatar. For every **MAEX Editor Only** under the
avatar root (including inactive objects), it removes these components from that same GameObject:

- Modular Avatar's `ModularAvatarBoneProxy`
- This package's constraint wrappers (`ModularAvatarExtensionsConstraintBase`)
- VRChat constraint components (`VRCConstraintBase`), when the VRChat SDK is present
- Unity constraint components (`IConstraint`), such as built-in constraints

The pass does not delete the GameObject, its children or its renderers, and it does not change its tag. Add the
`EditorOnly` tag to the object if it should be removed from the build.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
