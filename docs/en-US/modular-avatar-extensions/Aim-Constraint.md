# MAEX Aim Constraint

**Add Component &gt; Modular Avatar EX &gt; Constraint &gt; MAEX Aim Constraint** adds the wrapper for a Aim Constraint. It solves in the editor and, when the avatar is built, converts to the matching VRChat constraint (or the matching Unity constraint when the VRChat SDK is not installed).

![MAEX Aim Constraint inspector](/modular-avatar-extensions/aim-constraint.png)

An Aim Constraint points a local axis of the object at its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offset and let the solve win over moves. |
| **Rotation At Rest** | Rotation used on the axes the constraint does not affect. |
| **Rotation Offset** | Euler offset added to the rotation taken from the sources. |
| **Aim Axis** | Local axis pointed at the sources; defaults to (0, 0, 1). |
| **Up Axis** | Local axis kept pointing up; defaults to (0, 1, 0). |
| **World Up** | Where the up direction comes from: `SceneUp`, `ObjectUp`, `ObjectRotationUp`, `Vector`, or `None`. Defaults to `SceneUp`. |
| **World Up Vector** | Up direction used by the `Vector` mode; defaults to (0, 1, 0). |
| **World Up Transform** | Object the up direction is taken from in the `ObjectUp` and `ObjectRotationUp` modes. |
| **Freeze Rotation Axes** | Axes the constraint writes to. |
| **Rotation Decimal Places** | Decimal places kept when writing, 0 to 6 (default 4). |

The preview points **Aim Axis** toward the weighted average position of the sources. The up direction depends on **World
Up**: `SceneUp` uses world up; `ObjectUp` uses the direction from the target toward **World Up Transform** (falling
back to **Up Axis** when there is no usable object); `ObjectRotationUp` uses the **World Up Transform** rotation applied
to **Up Axis** (its local rotation when solving in local space); `Vector` uses the normalized **World Up Vector**; `None`
uses the normalized **Up Axis** (falling back to world up if it is zero). The look rotation is then adjusted from
forward onto the configured **Aim Axis**. The Euler **Rotation Offset** is added, and the result is blended with
**Rotation At Rest** on the affected axes. If there are no usable sources or the direction to them is zero, the rotation
is left alone.

**Activate** sets **Rotation Offset** so the object keeps its current rotation; **Zero** resets **Rotation Offset** to
zero. On build it becomes a `VRCAimConstraint` or a Unity `AimConstraint` with the aim and up axes, world up mode,
world up vector, world up transform, affected axes, at-rest rotation and offset.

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
