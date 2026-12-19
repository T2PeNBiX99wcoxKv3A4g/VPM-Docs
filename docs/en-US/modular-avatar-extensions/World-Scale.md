# MAEX World Scale

**Add Component &gt; Modular Avatar EX &gt; MAEX World Scale** keeps the object at a unit world scale, compensating for scaled parents. In the editor it updates the local scale to follow a world scale of (1, 1, 1); during the build it adds a scale constraint whose source is the package's bundled world reference prefab.

![MAEX World Scale inspector](/modular-avatar-extensions/world-scale.png)

The inspector has a **Settings** section with one toggle:

- **Editor Only**: when on, the component is skipped by the build pass and only the editor preview applies. When off (default), the build adds the runtime constraint.

An info box below reads *"The scale of this object follows the world scale."*

In the editor, `Update` runs for scene objects in edit mode (not during Play Mode), regardless of **Editor Only**. It computes the local scale that makes the object's world lossy scale equal to (1, 1, 1), rounded to two decimal places, and writes it when different. That local scale is one divided by the parent's lossy scale, or (1, 1, 1) when the object has no parent. Because rotation and shear from a non-uniformly scaled parent are not compensated, the result is exact only for uniformly scaled parents.

The build step is `WorldScalePass` in the **Generating** phase. It collects every World Scale component in the avatar whose **Editor Only** is off. It loads the bundled `World.prefab` by GUID (an object named `World` at the origin with identity transform), reporting **World Prefab Not Found** if that asset is missing. For each remaining component it adds a scale constraint to the object:

| Build environment | Component added | Source and settings |
| --- | --- | --- |
| VRChat SDK base present (`MAEX_VRCSDK3_BASE`) | `VRCScaleConstraint` | Source `World` prefab transform, weight 1; Locked and IsActive on. |
| No VRChat SDK base | Unity `ScaleConstraint` | Source transform `World` prefab transform, weight 1; locked and constraint active. |

In both cases the object's world scale follows the reference world prefab's unit scale. With **Editor Only** enabled, no constraint is added and the component is removed at PlatformFinish, leaving only the local scale the editor preview wrote. The component itself is removed from the built avatar.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
