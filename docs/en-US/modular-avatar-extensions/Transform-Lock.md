# MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** pins the object's local position, rotation and scale in the editor. It is an `[ExecuteInEditMode]` helper that writes the transform back every update while **Lock** is on, and it does not create a runtime constraint for the avatar.

![MAEX Transform Lock inspector](/modular-avatar-extensions/transform-lock.png)

The inspector has one collapsible **Settings** section:

| Field | Purpose |
| --- | --- |
| Lock | Master switch (`isLock`). While off, the component leaves the transform alone. Turning it on makes the component enforce the values below. |
| Position | The locked local position (`lockPosition`). |
| Rotation | The locked local Euler angles (`lockRotation`). |
| Scale | The locked local scale (`lockScale`). |
| Lock Position | Per-axis switch for X, Y and Z of the position. |
| Lock Rotation | Per-axis switch for X, Y and Z of the rotation. |
| Lock Scale | Per-axis switch for X, Y and Z of the scale. |

Above the values are two buttons that operate on all selected objects as one undoable change:

- **Activate** snapshots the object's current local position, local Euler angles and local scale into the fields and sets **Lock** on.
- **Zero** resets the fields to position (0, 0, 0), rotation (0, 0, 0) and scale (1, 1, 1), and sets **Lock** on.

In the editor, `Update` only runs for scene objects with **Lock** enabled. It compares each locked axis against the target and writes the local position, rotation or scale only when they differ, so an already-locked object is not rewritten every frame. Locked rotation values are wrapped into 0–360 before comparing, because `localEulerAngles` reads back in that range; this avoids an endless write loop for negative angles.

A warning is shown under the section: *"'Transform Lock' only works in the editor. To bind a position to an avatar bone, use 'Bone Proxy' instead."* There is no build pass: the component is simply removed from the built avatar, so the locked transform is whatever the editor left on the object and no runtime behaviour remains. Use a Modular Avatar Bone Proxy or one of the constraint wrappers when the binding has to exist in the built avatar.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
