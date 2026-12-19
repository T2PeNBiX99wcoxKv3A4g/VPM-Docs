# MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** moves the object carrying the component directly under the avatar root while the avatar is built. The component has no editable fields.

![MAEX Move To Root inspector](/modular-avatar-extensions/move-to-root.png)

The inspector shows a read-only **New Path** field. It displays `<avatar root name>/<object name>`, and if the object also has a **MAEX New Name** component with a non-empty **New Name**, that new name is shown instead. The path is refreshed periodically while the inspector is open.

The build step runs in the **Resolving** phase, in `MoveToRootPass`, after the New Name pass and inside NDMF's `AnimatorServicesContext`. The pass finds every **Move To Root** component in the avatar, including components on inactive objects. For each one:

- If the object's parent is already the avatar root, nothing happens.
- Otherwise the pass records the object's current virtual path with `ObjectPathRemapper`, so animation clips that target the object keep following it, then reparents the object to the avatar root. The object keeps its world position.

The component itself is removed at PlatformFinish. A corresponding [Move To Root Of Reference](./Move-To-Root-Of-Reference.md) component is processed by the same pass.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
