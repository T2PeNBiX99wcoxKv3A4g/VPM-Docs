# MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** renames the object during the avatar build, while keeping animation clips pointed at the renamed object.

![MAEX New Name inspector](/modular-avatar-extensions/new-name.png)

The inspector has a **Settings** section with:

- **New Name**: the name to give the object (`newName`). Its tooltip is *"The new name of this object"*. If the field is left empty, the component fills it with the object's current name when it is validated in the editor.
- **Change in Inspector**: a toggle (`changeOnInspector`) labeled **Change in Inspector**, tooltip *"Change name in inspector"*. When on, changing **New Name** in the editor also renames the scene object immediately, recorded as undo ("Change Object Name"), and marks both the object and component dirty. When off, the name only changes during the build.

Below the fields is a preview row of two disabled object fields, showing the current object, an arrow, and a second field whose label is the **New Name** value.

The build step is `NewNamePass` in the **Resolving** phase, before `MoveToRootPass` and inside `AnimatorServicesContext`. It finds every New Name component in the avatar, including inactive objects. A component whose **New Name** is empty reports *"The new name has not been set."* and is skipped. For the others, the pass first records the object's current virtual path with `ObjectPathRemapper` and then assigns the new name. Recording the path first is what lets animation clips follow the object after the rename instead of continuing to point at the old path. The component is removed at PlatformFinish.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
