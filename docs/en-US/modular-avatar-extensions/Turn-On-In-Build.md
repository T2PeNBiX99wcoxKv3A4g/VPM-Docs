# Turn On In Build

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

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraint Disabler](./Constraint-Disabler.md)
