# Friends-Only Object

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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
