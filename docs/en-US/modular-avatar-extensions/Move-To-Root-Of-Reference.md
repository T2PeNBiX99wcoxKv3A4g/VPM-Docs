# MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** moves the object named by its **Target** reference directly under the avatar root during the build. It can sit anywhere in the avatar; the referenced object is the one that moves.

![MAEX Move To Root Of Reference inspector](/modular-avatar-extensions/move-to-root-of-reference.png)

The inspector shows a **References** section containing:

- **Target**: the object whose parent should be moved to the avatar root, stored as an AvatarObjectReference path.
- **New Path**: a read-only preview of `<avatar root name>/<target name>` (or `None` when no target resolves).
- A help box that reads *"Choose the object that should be moved to the avatar root."* while no target is set, and *"This object will be moved to the avatar root: '{0}'"* once a target path is set, showing the reference path.

The build step is part of `MoveToRootPass` in the **Resolving** phase, after New Name and inside `AnimatorServicesContext`. For every Move To Root Of Reference component in the avatar (inactive ones included):

- An empty or missing reference path reports the **Invalid Reference Path** error and skips the component.
- The path is looked up from the avatar root with `AvatarRootTransform.Find`. If nothing is found, the **Reference Path Not Found** error is reported ("Can't find anything at path '{0}'.") and the component is skipped.
- Otherwise the referenced object's current virtual path is recorded for the animation path remapper, and that object is reparented to the avatar root.

As with Move To Root, the component is removed from the built avatar at PlatformFinish. Its reference is resolved from the recorded path, so keep the reference pointing at an object inside the avatar.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
