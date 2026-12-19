# MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** keeps an object following another object's transform in the editor, with optional offsets and per-axis locks. Like Transform Lock it is an editor-only helper with no build pass.

![MAEX Transform Follower inspector](/modular-avatar-extensions/transform-follower.png)

At the top are **Activate** and **Zero**, followed by a **References** section and a collapsible **Settings** section.

| Field | Section | Purpose |
| --- | --- | --- |
| Active | References | Turns following on or off (`isActive`). When off, the object stays where it is. Default on. |
| Target | References | The object to follow (`reference`, an AvatarObjectReference resolved from the avatar root). |
| Lock | Settings | When on, the offsets stay fixed and the component keeps driving the object to them. When off, moving the object in the editor rebakes the move into the offsets, so the object stays where you placed it. |
| Position Offset | Settings | Offset from the target in the target's local space; it is rotated and scaled by the target. |
| Rotation Offset | Settings | Euler rotation offset applied on top of the target's rotation. |
| Scale Offset | Settings | Multiplier on the target's lossy (world) scale. |
| Lock Position | Settings | Per-axis switch for X, Y and Z of the position. |
| Lock Rotation | Settings | Per-axis switch for X, Y and Z of the rotation. |
| Lock Scale | Settings | Per-axis switch for X, Y and Z of the scale. |
| Position Decimal Places | Settings | Rounding decimals for position, 0–6, default 4. |
| Rotation Decimal Places | Settings | Rounding decimals for rotation, 0–6, default 4. |
| Scale Decimal Places | Settings | Rounding decimals for scale, 0–6, default 4. |

In the editor, the component runs `Update` while the object is a scene object and **Active** is on. It resolves **Target**, then applies the offsets: position is the target's `TransformPoint` of **Position Offset**, rotation is the target's rotation multiplied by the Euler **Rotation Offset**, and scale is the target's lossy scale component-wise multiplied by **Scale Offset**. Each result is rounded to its decimal setting and written only on axes whose lock is on, and only when the value actually changed. Rotation comparison uses an angular tolerance so wrapped Euler values do not dirty the scene every frame.

When **Lock** is off, the component detects that the object was moved by something else since the last apply and recomputes the offsets from the object's current world pose relative to the target. When **Lock** is on, the three offset fields are disabled in the inspector, while the lock axes and decimal sliders stay editable because they are not offsets.

The buttons behave as follows:

- **Activate** first looks for a Bone Proxy (see below), recomputes the offsets from the object's current pose relative to the target, then sets both **Active** and **Lock** on. If no target is available it returns without changing the offsets or flags.
- **Zero** zeroes the position and rotation offsets, sets scale offset to (1, 1, 1), and sets **Active** and **Lock** on.

If a `ModularAvatarBoneProxy` is present on the same object and has a target, the component's change hook copies the Bone Proxy's target into **Target** and sets the Bone Proxy's attachment mode to `AsChildKeepWorldPose`. In the inspector, the **Target** field is then hidden and an info box is shown instead: *"Bone Proxy component detected. The target will follow the Bone Proxy's target."* Otherwise the **Target** field is shown using the package's object-reference picker.

A warning is shown at the bottom: *"'Transform Follower' only works in the editor. To bind a position to an avatar bone, use 'Bone Proxy' instead."* There is no build pass; the component is removed from the built avatar, and the object simply keeps the last transform the editor gave it.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
