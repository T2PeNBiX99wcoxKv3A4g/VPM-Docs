# MAEX Rotation Constraint

**Add Component &gt; Modular Avatar EX &gt; Constraint &gt; MAEX Rotation Constraint** adds the wrapper for a Rotation Constraint. It solves in the editor and, when the avatar is built, converts to the matching VRChat constraint (or the matching Unity constraint when the VRChat SDK is not installed).

![MAEX Rotation Constraint inspector](/modular-avatar-extensions/rotation-constraint.png)

A Rotation Constraint follows the rotations of its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offset and let the solve win over moves. |
| **Rotation At Rest** | Rotation used on the axes the constraint does not affect. |
| **Rotation Offset** | Euler offset added to the rotation taken from the sources. |
| **Freeze Rotation Axes** | Axes the constraint writes to. |
| **Rotation Decimal Places** | Decimal places kept when writing, 0 to 6 (default 4). |

The preview blends the source rotations with a weighted, normalized-lerp average (the same way Unity and VRChat blend
quaternion sources), multiplies by the Euler **Rotation Offset**, and blends with **Rotation At Rest** in the object's
parent space filtered by the affected axes and the weight. The mask applies to the object's local rotation, so axes the
constraint does not name stay where they are. **Activate** bakes the offset from the current rotation and the source
average; **Zero** resets the offset to zero.

On build it becomes a `VRCRotationConstraint` or a Unity `RotationConstraint` with the at-rest rotation, offset and
affected axes.

## Shared inspector

All six wrappers share the same inspector layout, with the constraint-specific rows inside **Constraint Settings**.

At the top:

- **Activate** recomputes the offsets so the constrained object keeps the transform it currently has.
- **Zero** resets the offsets to the values that leave the sources unchanged (zero for positions and rotations, one for
  scale).
- **Is Active** turns the constraint solving and conversion on or off.
- **Weight** is the overall influence of the constraint, shown as a 0 to 1 slider. Turning on **Free Edit** replaces the
  slider with a plain number field that accepts any value, and the preview blends with that value without clamping it.

**Locked** sits at the top of **Constraint Settings**. It keeps the offsets as they are so the constraint keeps driving
the object even when it is moved. While it is off, offsets follow the object in edit mode: if something moves the
constrained object, the offsets are rebaked so the move is kept. While **Locked** is on, the lockable offset and
at-rest fields are disabled; axis toggles and decimal places stay editable.

Below the top rows are the sections:

| Section | Contents |
| --- | --- |
| **Constraint Settings** | **Locked** and the fields of that constraint type (at-rest values, offsets, affected axes, decimal places, and for Aim/Look At the rotation axes and up settings). |
| **Sources** | The list of sources the constrained value is taken from. The list can be reordered, rows can be added and removed from the footer, and multiple rows can be selected. |
| **Advanced Settings** | **Target Transform**, **Smoothing Factor**, **Solve In Local Space**, **Freeze To World**, and **Rebake Offsets When Unfrozen**. |
| **Build** | **Editor Only**, which shows a warning box while enabled. |

Every **Source** row contains:

- **Source**: an avatar object reference. It is resolved again after the other build steps have moved the hierarchy
  around, so it follows the object Modular Avatar ends up with.
- **Weight**: how much the source contributes, with the same 0 to 1 slider and its own **Free Edit** toggle for
  unclamped values.
- **Position Offset** and **Rotation Offset**: shown only on a Parent Constraint, where each source carries its own
  offsets.

A source with no target is skipped with a warning ("A constraint source is missing") during the build. In the editor
preview, sources that are null, have no resolved target, or have a weight of zero or less are ignored.

### Advanced Settings

These options correspond to VRChat constraint features and are copied only when the wrapper converts to a VRChat
constraint; the Unity conversion carries the weight, active state, locked state and sources only.

- **Target Transform**: the object the constraint drives. Leave it empty to drive the object the component sits on.
- **Smoothing Factor**: how long the constraint takes to reach its target instead of snapping there. It is not limited
  to 1. The preview shows the pose it settles on, not the frames spent transitioning.
- **Solve In Local Space**: solve using the sources' local position, rotation and scale and write the target's local
  transform instead of working in world space.
- **Freeze To World**: ignore the sources and keep the world pose until this is turned off. The preview holds the pose
  the same way.
- **Rebake Offsets When Unfrozen**: when **Freeze To World** is turned off, bake the offsets first so the object stays
  where it was frozen instead of jumping back.

### Build behavior and Editor Only

The conversion runs in the NDMF build phase after Modular Avatar, so references to objects Modular Avatar moved or
merged resolve to the final objects. Every field the built constraint has a counterpart for is copied over, and the
wrapper component is removed. Animation curves that animate a wrapper are retargeted to the converted constraint: curves
on weights, at-rest/offset values, axis toggles, roll and similar fields are renamed to the Unity constraint property
names (or the VRChat constraint equivalents when the VRChat SDK is installed), including source weights and per-source
Parent Constraint offsets. The VRChat-only fields are renamed to their VRChat constraint properties, and curves on
editor-only flags or preview helpers have no counterpart and are left where they do nothing. On VRChat, only the first
few source entries can be animated and curves past that limit are not redirected.

When **Editor Only** is enabled, nothing is built from the wrapper: the component is removed during the build and the
object keeps the transform the editor preview gave it. The inspector shows the warning *"Editor only: nothing is built
from this constraint, and this component is removed when the avatar is built. The object keeps the transform the
preview gave it."*

The info box at the bottom of every constraint inspector reads *"Converted when the avatar is built: into a VRChat
constraint, or into a Unity constraint when the VRChat SDK is not installed."*

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
