# Local Only Object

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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
