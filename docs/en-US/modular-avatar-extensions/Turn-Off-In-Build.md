# Turn Off In Build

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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
