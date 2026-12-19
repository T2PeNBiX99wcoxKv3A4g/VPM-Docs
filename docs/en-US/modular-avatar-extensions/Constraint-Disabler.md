# Constraint Disabler (deprecated)

**MAEX Constraint Disabler** turns a constraint off while editing and turns it back on during the build, so the
constraint does not move the object in the editor but still works in the built avatar.

This component is deprecated because MAEX constraint wrappers now handle editor preview themselves. Existing
components still work at build, and the component is hidden from the Add Component menu. Converting a constraint
with **Convert To MAEX Constraint**, or **GameObject &gt; Modular Avatar EX &gt; Convert Constraints To MAEX**,
automatically removes the matching Constraint Disabler. The Inspector shows a deprecation notice with no replacement
button.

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
