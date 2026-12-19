# Reactive Objects

The **Modular Avatar EX** menu adds reactive and build-state components that change a GameObject's active state at
build time or while editing. They cover conditions driven by avatar parameters, turning objects on or off for the
build, keeping editor-only helper objects out of the build, and temporarily disabling constraints while editing.

All of these components are added from **Add Component &gt; Modular Avatar EX &gt; ...** and are removed from the
avatar at the end of the build.

## Param-Only Object

**MAEX Param-Only Object** controls the object's visibility with animator parameters, without a Modular Avatar
Object Toggle or hand-written animations. During the build the object is activated and an FX layer is added that
disables it when its parameter conditions are not met.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Param-Only Object**.

![MAEX Param-Only Object inspector](/modular-avatar-extensions/param-only-object.png)

| Field | Description |
|-------|-------------|
| **Invert Condition** | Stored on the component (`reverse`). In the current build pass and preview this value is not read; the condition direction comes from each entry's **Target Value**. Use a Target Value of 0 (or one of the variants below) to invert a condition. |
| Parameter list | Reorderable list with **+** / **-** buttons. An empty list shows **List is empty**. Each entry stores a parameter name, a type (**Float**, **Int** or **Bool**) and a **Target Value** drawn as the matching field type (float, integer or toggle). |

All parameters on the object are merged across every param-only component on the same GameObject; duplicate
parameter names keep the first entry. The object is visible only when all listed conditions are met.

**Editor behavior**

The NDMF preview renders the object's default visibility with every parameter at its default value of 0. It hides a
`MeshRenderer` or `SkinnedMeshRenderer` proxy when any condition has a positive **Target Value**, and respects the
authored active state of the object and its ancestors. The preview is controlled by a **Param Only Object** preview
toggle and does not change the scene object's active state.

**Build behavior**

`ParamOnlyObjectPass` runs in the **Transforming** phase before Modular Avatar, on VRChat avatars only.

- Every target object is activated so the generated animation can hide it.
- The pass collects all parameters on the object, reporting a non-fatal **No Parameters** error and skipping objects
  with no entries. A missing GameObject reports **Game Object Is Missing**.
- It adds the FX layer **Modular Avatar EX: Param Only** (Override, weight 1) with a default state holding a direct
  blend tree. Each condition is a 1D blend tree on its parameter between a shared empty clip and a clip that keys
  `m_IsActive` to 0. All children are weighted by Modular Avatar's internal `__ModularAvatarInternal/One` parameter.
- A positive Target Value hides the object at parameter value 0 and shows it once the parameter reaches the Target
  Value; a Target Value of 0 hides it once the parameter reaches 1.
- Parameters missing from the FX controller are declared as **Float** with default 0. The stored **Float/Int/Bool**
  type only selects the inspector editor for **Target Value**.
- If the avatar has no FX controller, the objects are activated but no layer is generated, so they stay visible.

Requires a VRChat avatar; the pass is registered for the VRChat Avatar 3.0 platform.

## Local Only Object

**MAEX Local Only Object** is a preset param-only component that shows the object while the local player is
viewing the avatar. It has only the **Invert Condition** toggle.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Local Only Object**.

![MAEX Local Only Object inspector](/modular-avatar-extensions/local-only-object.png)

It generates the parameter `IsLocal`:

| Invert Condition | Generated condition | Behavior |
|------------------|---------------------|----------|
| Off | `IsLocal = 1` (true) | Hidden at default value 0, shown when `IsLocal` is 1 (local player). |
| On | `IsLocal = 0` (false) | Shown when `IsLocal` is 0, hidden when `IsLocal` is 1. |

Unlike the configurable component, the toggle is converted to the generated Target Value. It uses the same
`ParamOnlyObjectPass` and preview as **Param-Only Object**: the object is activated in the build, the condition is
written to the **Modular Avatar EX: Param Only** FX layer, and the component is VRChat-avatar only.

## Friends-Only Object

**MAEX Friends-Only Object** is a preset param-only component controlled by the friends-list state of the viewer.
It has only the **Invert Condition** toggle.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Friends-Only Object**.

![MAEX Friends-Only Object inspector](/modular-avatar-extensions/friends-only-object.png)

It generates the parameter `IsOnFriendsList`:

| Invert Condition | Generated condition | Behavior |
|------------------|---------------------|----------|
| Off | `IsOnFriendsList = 1` (true) | Hidden at default value 0, shown when `IsOnFriendsList` is 1. |
| On | `IsOnFriendsList = 0` (false) | Shown when `IsOnFriendsList` is 0, hidden when `IsOnFriendsList` is 1. |

It shares the **Param-Only Object** build pass, generated FX layer, preview behavior and VRChat-avatar requirement.

## Preview Mode-Only Object

**MAEX Preview Mode-Only Object** is a preset param-only component controlled by the `PreviewMode` parameter. It has
only the **Invert Condition** toggle.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Preview Mode-Only Object**.

![MAEX Preview Mode-Only Object inspector](/modular-avatar-extensions/preview-mode-only-object.png)

It generates the parameter `PreviewMode`:

| Invert Condition | Generated condition | Behavior |
|------------------|---------------------|----------|
| Off | `PreviewMode = 1` (true) | Hidden at default value 0, shown when `PreviewMode` is 1. |
| On | `PreviewMode = 0` (false) | Shown when `PreviewMode` is 0, hidden when `PreviewMode` is 1. |

It shares the **Param-Only Object** build pass, generated FX layer, preview behavior and VRChat-avatar requirement.

## Turn On In Build

**MAEX Turn On In Build** activates its GameObject during the avatar build.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Turn On In Build**.

![MAEX Turn On In Build inspector](/modular-avatar-extensions/turn-on-in-build.png)

Under **Settings**:

| Field | Default | Description |
|-------|---------|-------------|
| **Is Early** | Off | Apply the change before Modular Avatar runs, in the Generating phase. |
| **Preview** | On | Apply the change in the editor as well. |

The info box reads: *This object will be enabled in the avatar build process.*

**Editor behavior**

The **Turn On or Off** NDMF preview computes each renderer's visible state by walking from the renderer up to the
avatar root. At each object it starts from the authored active state, applies any **Turn Off In Build** with
**Preview** on, then any **Turn On In Build** with **Preview** on. Turning on therefore wins over turning off on the
same object. A disabled ancestor still hides everything under it. Only `MeshRenderer` and `SkinnedMeshRenderer` proxies
are affected; the scene objects are not modified, and components with **Preview** off are ignored.

**Build behavior**

Both turn-in-build components are handled by two passes that set the GameObject's active state:

- **Is Early** on: `TurnInBuildEarlyPass` in the **Generating** phase, before Modular Avatar reads the active states
  of the avatar.
- **Is Early** off: `TurnInBuildDelayPass` in the **Transforming** phase, after Modular Avatar has run.

Each pass finds the components under the avatar root including inactive objects. Within a pass, **Turn Off**
components are applied first and **Turn On** components second, so an object carrying both ends up active. The
GameObjects are only changed if their current state differs. The passes run on all platforms, not only VRChat avatars.

## Turn Off In Build

**MAEX Turn Off In Build** deactivates its GameObject during the avatar build. It is the inverse of **Turn On In
Build**.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Turn Off In Build**.

![MAEX Turn Off In Build inspector](/modular-avatar-extensions/turn-off-in-build.png)

Under **Settings** it has the same fields: **Is Early** (default off) and **Preview** (default on). The info box
reads: *This object will be disabled in the avatar build process.*

**Editor behavior**

The **Turn On or Off** preview hides the renderer when the object or any ancestor is turned off with **Preview** on.
As with **Turn On In Build**, a **Turn On In Build** on the same object wins over this component, and turning on a
child does not override an inactive parent.

**Build behavior**

It uses the same two passes as **Turn On In Build**. With **Is Early** on, the object is deactivated in
**Generating** before Modular Avatar; with it off, the object is deactivated in **Transforming** after Modular Avatar.
In both cases inactive objects are included in the search.

## Editor Only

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

## Constraint Disabler

**MAEX Constraint Disabler** turns a constraint off while editing and turns it back on during the build, so the
constraint does not move the object in the editor but still works in the built avatar.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler**. The menu item
**GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** adds one to every constraint found on the selected
GameObject and its children, skipping objects that already have one; it shows a dialog when there are no constraints
or all of them are already covered.

![MAEX Constraint Disabler inspector](/modular-avatar-extensions/constraint-disabler.png)

Under **Settings**:

| Field | Default | Description |
|-------|---------|-------------|
| **Constraint** | Auto-filled | The constraint component to disable. If empty, the first constraint on the same GameObject is selected when the component is validated. |
| **Is Active** | On | When off, the disabler does nothing and leaves the constraint as set in the editor and in the build. |

The info box reads: *The constraint will be disabled before the build and enabled again during it.*

**Editor behavior**

When the component is validated or edited (outside play mode) with **Is Active** on, it disables the target
constraint: VRChat constraints have `IsActive` set to false, this package's constraint wrappers have `isActive` set to
false, and Unity constraints have their `constraintActive` property set to false. This stops the constraint from
solving and writing to the transform while the avatar is assembled. The field accepts a **Constraint** component and
shows the validation error **The target component is not a constraint component** when the assigned component is not
supported; the field is hidden when the valid constraint is on the same GameObject and is the only one there.

**Build behavior**

`ConstraintDisablerPass` runs in the **Generating** phase, on VRChat avatars only, before constraint wrappers are
converted.

- Disablers with **Is Active** off are skipped.
- A missing target reports the error **Constraint Not Found** (*The constraint component could not be found.*).
- VRChat constraints are enabled with `IsActive = true`, package constraint wrappers with `isActive = true`, and
  Unity constraints with `constraintActive = true` through their active property.
- Any other component type reports **Unknown Constraint Type** (*The target component is not a constraint
  component.*).

Because the pass runs before conversion passes, a wrapper restored here becomes an active constraint in the built
avatar.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraints](./Constraints.md)
