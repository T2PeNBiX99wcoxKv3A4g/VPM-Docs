# Preview Mode-Only Object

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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
