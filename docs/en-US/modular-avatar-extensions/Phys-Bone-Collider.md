# MAEX Phys Bone Collider

![MAEX Phys Bone Collider inspector](/modular-avatar-extensions/phys-bone-collider.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider**. The component builds into a `VRCPhysBoneCollider`.

**Root Transform** is an object reference at the top of the Inspector. The rest is split into three sections:

## Global Collision

**Global Collision** uses `AdvancedBool` values **False**, **True** and **Other** (default **False**). **Content Types** is shown when Global Collision is **Other**, and **Allow Self** / **Allow Others** are shown when it is **Other** and Content Types includes **Avatar**. Changing Global Collision away from **False** sets Content Types to **Everything**; setting it back to **False** sets it to **Nothing**. Defaults for the two allow toggles are on.

## Shape

| Field | What it controls |
| --- | --- |
| **Shape Type** | **Sphere** (default), **Capsule** or **Plane**. |
| **Radius** | Sphere or capsule radius (default `0.5`). |
| **Height** | Capsule height (default `2`). |
| **Position** | Local position offset of the shape (default `0`). |
| **Rotation** | Local rotation offset, edited as Euler angles (identity by default). |
| **Inside Bounds** | Keeps colliding bones inside the shape instead of outside it. |
| **Bones As Spheres** | Treats colliding bones as spheres rather than capsules. |

## Gizmos

**Gizmo Color** defaults to green, the VRChat collider colour. The collider shape is drawn in the Scene view using the resolved root transform, rotation offset and largest axis scale.

## Conversion to VRCPhysBoneCollider

At build the pass adds a `VRCPhysBoneCollider`, copies matching fields and resolves **Root Transform** (falling back to the wrapper's transform). If the GameObject already has a `VRCPhysBoneCollider`, the wrapper is skipped with a non-fatal message and removed.

## Converting existing VRChat dynamics

You can convert existing VRChat dynamics components into the wrappers without waiting for a build. The component context menu on `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` and `VRCContactReceiver` offers **Convert To MAEX Phys Bone**, **Convert To MAEX Phys Bone Collider**, **Convert To MAEX Contact Sender** and **Convert To MAEX Contact Receiver**. Batch items under **GameObject &gt; Modular Avatar EX** convert every matching component under the selection: **Convert Phys Bones To MAEX**, **Convert Phys Bone Colliders To MAEX**, **Convert Contact Senders To MAEX** and **Convert Contact Receivers To MAEX**.

Conversion copies the VRChat component's values by name, converts transform references to object references, and replaces the VRChat component with the wrapper. The corresponding Root Transform Path wrapper on the GameObject, if any, is removed because the wrapper holds references directly. Conversion is refused and reported when there is nothing to convert, the object already has the wrapper, or the object is not under an avatar; transform, ignored-transform or collider references outside the avatar also refuse the conversion so they are not lost. Conversion is refused with an error when the same GameObject already has the matching MAEX wrapper.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
