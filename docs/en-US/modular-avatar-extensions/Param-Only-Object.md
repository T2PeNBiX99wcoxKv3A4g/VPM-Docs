# Param-Only Object

**MAEX Param-Only Object** controls the object's visibility with animator parameters, without a Modular Avatar
Object Toggle or hand-written animations. During the build the object is activated and an FX layer is added that
disables it when its parameter conditions are not met.

Add it with **Add Component &gt; Modular Avatar EX &gt; MAEX Param-Only Object**.

![MAEX Param-Only Object inspector](/modular-avatar-extensions/param-only-object.png)

| Field | Description |
|-------|-------------|
| **Invert Condition** | Stored on the component (`reverse`). In the current build pass and preview this value is not read; the condition direction comes from each entry's **Target Value**. Use a Target Value of 0 (or one of the preset variants such as [Local Only Object](./Local-Only-Object.md)) to invert a condition. |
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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
