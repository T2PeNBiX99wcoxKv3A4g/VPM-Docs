# Constraints

The **Modular Avatar EX &gt; Constraint** components wrap the six transform constraints so they can be edited and
previewed while you assemble an avatar:

- **MAEX Parent Constraint** (`ModularAvatarExtensionsParentConstraint`)
- **MAEX Position Constraint** (`ModularAvatarExtensionsPositionConstraint`)
- **MAEX Rotation Constraint** (`ModularAvatarExtensionsRotationConstraint`)
- **MAEX Scale Constraint** (`ModularAvatarExtensionsScaleConstraint`)
- **MAEX Aim Constraint** (`ModularAvatarExtensionsAimConstraint`)
- **MAEX Look At Constraint** (`ModularAvatarExtensionsLookAtConstraint`)

Each wrapper solves itself in the editor, so the constrained object moves, rotates or scales while you edit without
entering play mode. When the avatar is built, the wrapper is replaced by the matching VRChat constraint
(`VRCParentConstraint`, `VRCPositionConstraint`, `VRCRotationConstraint`, `VRCScaleConstraint`, `VRCAimConstraint`, or
`VRCLookAtConstraint`). When the VRChat SDK is not installed, it is converted to the matching Unity constraint
(`ParentConstraint`, `PositionConstraint`, `RotationConstraint`, `ScaleConstraint`, `AimConstraint`, or
`LookAtConstraint`) instead.

Add a component from **Add Component &gt; Modular Avatar EX &gt; Constraint &gt; MAEX Parent Constraint** (and likewise
for the other types).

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

## MAEX Parent Constraint

![MAEX Parent Constraint inspector](/modular-avatar-extensions/parent-constraint.png)

A Parent Constraint follows the position and rotation of its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offsets and let the solve win over moves. |
| **Position At Rest** | Position used on the axes the constraint does not affect. |
| **Rotation At Rest** | Rotation used on the axes the constraint does not affect. |
| **Freeze Position Axes** | Axes the constraint writes the position to. |
| **Freeze Rotation Axes** | Axes the constraint writes the rotation to. |
| **Position Decimal Places** | Decimal places kept when writing the position, 0 to 6 (default 4). |
| **Rotation Decimal Places** | Decimal places kept when writing the rotation, 0 to 6 (default 4). |

Unlike the Position and Rotation Constraints, a Parent Constraint has no single offset field: each source carries its
own **Position Offset** and **Rotation Offset**. In the preview, a source puts the object at its position plus its
rotation applied to the position offset (the offset is not scaled by the source), and its rotation multiplied by the
rotation offset. The position is the weighted average of those points, blended from **Position At Rest** by the weight.
The rotation is the weighted normalized-lerp average of the sources, blended with **Rotation At Rest** in the object's
parent space and filtered by the affected axes. **Activate** distributes the position and rotation difference to every
source's offsets so the average lands on the object; **Zero** clears every source's position and rotation offsets.

On build, the VRChat parent constraint keeps the offsets per source (`ParentPositionOffset` and `ParentRotationOffset`),
and the Unity `ParentConstraint` receives them as its translation and rotation offset arrays.

## MAEX Position Constraint

![MAEX Position Constraint inspector](/modular-avatar-extensions/position-constraint.png)

A Position Constraint follows the positions of its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offset and let the solve win over moves. |
| **Position At Rest** | Position used on the axes the constraint does not affect. |
| **Position Offset** | Offset added to the averaged position of the sources. |
| **Freeze Position Axes** | Axes the constraint writes to. |
| **Position Decimal Places** | Decimal places kept when writing, 0 to 6 (default 4). |

The preview takes the weighted average of the source positions, adds **Position Offset**, and blends from **Position At
Rest** by the weight, writing only the enabled axes. Sources are read in the space the constraint solves in: world
space normally, or their local transforms when **Solve In Local Space** is on. **Activate** bakes the offset from the
current target position and the source average; **Zero** resets the offset to zero.

On build it becomes a `VRCPositionConstraint` or a Unity `PositionConstraint` with the at-rest position, offset and
affected axes.

## MAEX Rotation Constraint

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

## MAEX Scale Constraint

![MAEX Scale Constraint inspector](/modular-avatar-extensions/scale-constraint.png)

A Scale Constraint follows the scales of its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offset and let the solve win over moves. |
| **Scale At Rest** | Scale used on the axes the constraint does not affect; defaults to (1, 1, 1). |
| **Scale Offset** | Scale multiplier applied to the scale taken from the sources; defaults to (1, 1, 1). |
| **Freeze Scale Axes** | Axes the constraint writes to. |
| **Scale Decimal Places** | Decimal places kept when writing, 0 to 6 (default 4). |

Because the VRChat scale constraint multiplies its source scales, the preview blends source scales as a weighted
geometric mean so the editor result matches the built avatar. A source with a zero or negative scale component has no
logarithm, so the preview falls back to a plain weighted average in that case. The result is multiplied by **Scale
Offset** (`Vector3.Scale`), blended from **Scale At Rest** by the weight, and written only on the enabled axes.
**Activate** sets the offset to the current target scale divided by the source average; **Zero** resets the offset to
(1, 1, 1).

On build it becomes a `VRCScaleConstraint` or a Unity `ScaleConstraint` with the at-rest scale, offset and affected
axes.

## MAEX Aim Constraint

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

## MAEX Look At Constraint

![MAEX Look At Constraint inspector](/modular-avatar-extensions/look-at-constraint.png)

A Look At Constraint turns the object to face its sources. Its **Constraint Settings** contain:

| Field | Meaning |
| --- | --- |
| **Locked** | Keep the current offset and let the solve win over moves. |
| **Rotation At Rest** | Rotation used on the axes the constraint does not affect. |
| **Rotation Offset** | Euler offset added to the rotation taken from the sources. |
| **Roll** | Roll around the look direction in degrees, from -180 to 180. |
| **Use Up Transform** | Keep the object's up direction pointing at **World Up Transform**. |
| **World Up Transform** | Object used as the up target while **Use Up Transform** is on. |
| **Rotation Decimal Places** | Decimal places kept when writing, 0 to 6 (default 4). |

The preview looks at the weighted average position of the sources from the target's position. The up direction is world
up, or the direction from the target toward **World Up Transform** when **Use Up Transform** is on. **Roll** is applied
around the look direction with the Unity and VRChat sign convention (a negative Z rotation), then the **Rotation Offset**
is added and the result is blended with **Rotation At Rest** by the weight. All rotation axes are written; there is no
axis mask on this constraint. If there are no usable sources or the direction to them is zero, the rotation is left
alone.

**Activate** sets **Rotation Offset** so the object keeps its current rotation; **Zero** resets both **Rotation Offset**
and **Roll** to zero. On build it becomes a `VRCLookAtConstraint` or a Unity `LookAtConstraint` with the at-rest
rotation, offset, roll, up transform toggle and world up transform.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Reactive Objects](./Reactive-Objects.md): the Constraint Disabler, which switches a VRChat/Unity constraint or a MAEX
  constraint wrapper off while editing and turns it back on during the build so the converted constraint is active.
