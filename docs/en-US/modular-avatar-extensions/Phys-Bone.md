# MAEX Phys Bone

![MAEX Phys Bone inspector](/modular-avatar-extensions/phys-bone.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone**. The component builds into a `VRCPhysBone`.

At the top is **Version**, offering the VRChat PhysBone algorithm versions (`Version_1_1` is the default, `Version_1_0` is the older one). Changing it opens a warning dialog explaining that values may need to be adjusted; the dialog has **Open Documentation** and **Continue** buttons. The question mark next to Version opens the PhysBone versions documentation. Section headers also carry a **?** button that opens the matching VRChat PhysBone documentation section.

## Preview

The **Preview** section runs the Phys Bone in the editor without entering Play Mode. The button reads **Start Preview** while stopped and **Stop Preview** while running, and **Apply Position** is enabled while a preview is running. Every selected Phys Bone can be previewed together.

- **Start Preview** / **Stop Preview** starts or stops the simulation for the selected wrappers.
- While running, drag a bone in the Scene view to pull it; hold **Shift** when releasing to keep it in the pose it was dragged to.
- **Stop Preview** restores every bone to its original transform.
- **Apply Position** keeps the pose the bones are currently in as one undoable change and stops the preview.

The preview stops automatically on script reload or play mode transition.

## Transforms

| Field | What it controls |
| --- | --- |
| **Root Transform** | Object reference to the root bone of the chain. |
| **Ignore Transforms** | Reorderable list of object references excluded from the chain. |
| **Ignore Other Phys Bones** | Ignores the roots of other Phys Bones on the avatar. On by default. |
| **Endpoint Position** | Optional endpoint offset for an end bone. |
| **Multi-Child Type** | How a branch with several children is handled: **Ignore**, **First** or **Average**. |

## Forces

**Integration Type** selects **Simplified** or **Advanced**. **Pull**, **Spring**, **Stiffness**, **Gravity**, **Gravity Falloff** and **Immobile** are shown as `0`–`1` sliders with input boxes. **Immobile Type** selects **All Motion** or **World**. The default forces are Pull, Spring and Stiffness `0.2`; gravity and immobile start at `0`.

## Limits

**Limit Type** selects **None**, **Angle**, **Polar** or **Hinge**, and defaults to **None**. **Max Angle X** and **Max Angle Z** are `0`–`180` sliders that start at `45`. **Limit Rotation** and **Static Freeze Axis** are `Vector3` fields.

## Collision

**Radius** is the collision radius of the chain (default `0`). **Allow Collision** is an `AdvancedBool` with **False**, **True** and **Other**. The nested **Collision Filter** section exposes **Allow Self**, **Allow Others** and **Content Types**; it is shown when **Allow Collision** is **Other**, and the two allow toggles are additionally shown only while **Content Types** includes **Avatar**. **Content Types** offers **Nothing**, **Avatar**, **World**, **Avatar + World**, **Everything** and **Custom**.

**Colliders** is a reorderable list of object references. At build each reference is resolved to a `VRCPhysBoneColliderBase` on that object; references with no target or no collider component are skipped with a log message. Allow Collision defaults to **True** with a filter that allows self and others and all content types.

## Stretch & Squish

**Stretch Motion** is a `0`–`1` slider; **Max Stretch** is a float (default `0`); **Max Squish** is a `0`–`1` slider (default `0`).

## Grab & Pose

**Allow Grabbing** and **Allow Posing** are `AdvancedBool` fields, both **True** by default. Each has a nested filter section (**Grab Filter**, **Pose Filter**) that appears when the permission is **Other** and contains **Allow Self** and **Allow Others**. **Grab Movement** is a slider from `0` to `1` (default `0.5`), and **Snap To Hand** is a toggle (off by default).

## Options

- **Parameter**: optional Phys Bone parameter name (empty by default).
- **Is Animated**: only enable it if the bone transforms affected by this component are animated. A warning help box below the toggle reminds that leaving it off is better for performance.
- **Reset When Disabled**: resets the Phys Bone when it is disabled.

## Animatable curves

Every animatable value has a small **C** button next to it (on value rows such as Pull, Spring, Radius and Max Angle, it changes to **X** while a curve is present). Pressing **C** adds a default constant curve and shows the curve rows below; pressing **X** removes the curves. For **Limit Rotation**, three curves labelled **XYZ** are shown. An empty curve means the plain field value is used.

## Gizmos

**Show Gizmos** toggles the Scene view drawing. **Gizmo Color** defaults to white, **Bone Opacity** and **Limit Opacity** default to `0.5`. The gizmo draws the chain as the VRChat component does — bone lines, collision capsules, limit shapes and the colliders the Phys Bone uses — with the radius and limit curves applied along the chain.

## Conversion to VRCPhysBone

At build the pass adds a `VRCPhysBone` to the GameObject, copies matching fields (including **Parameter**, curves, filters and gizmo settings), resolves **Root Transform** to a transform (falling back to the wrapper's own transform if the reference resolves to nothing), resolves **Ignore Transforms**, and resolves each **Colliders** entry to a `VRCPhysBoneColliderBase`. If the resolutions leave a collider missing, the build logs a non-fatal message. If the GameObject already has a `VRCPhysBone`, the wrapper is skipped with a non-fatal message and removed.

## Converting existing VRChat dynamics

You can convert existing VRChat dynamics components into the wrappers without waiting for a build. The component context menu on `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` and `VRCContactReceiver` offers **Convert To MAEX Phys Bone**, **Convert To MAEX Phys Bone Collider**, **Convert To MAEX Contact Sender** and **Convert To MAEX Contact Receiver**. Batch items under **GameObject &gt; Modular Avatar EX** convert every matching component under the selection: **Convert Phys Bones To MAEX**, **Convert Phys Bone Colliders To MAEX**, **Convert Contact Senders To MAEX** and **Convert Contact Receivers To MAEX**.

Conversion copies the VRChat component's values by name, converts transform references to object references, and replaces the VRChat component with the wrapper. The corresponding Root Transform Path wrapper on the GameObject, if any, is removed because the wrapper holds references directly. Conversion is refused and reported when there is nothing to convert, the object already has the wrapper, or the object is not under an avatar; transform, ignored-transform or collider references outside the avatar also refuse the conversion so they are not lost. Conversion is refused with an error when the same GameObject already has the matching MAEX wrapper.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
