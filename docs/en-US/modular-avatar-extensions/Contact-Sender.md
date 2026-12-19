# MAEX Contact Sender

![MAEX Contact Sender inspector](/modular-avatar-extensions/contact-sender.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender**. The component builds into a `VRCContactSender`. The Inspector has **Shape**, **Filtering** and **Gizmos** sections, with **?** help buttons on Shape and Filtering that open the VRChat Contacts documentation.

## Shape

| Field | Visibility and meaning |
| --- | --- |
| **Shape Type** | **Sphere** (default), **Capsule** or **Box**. |
| **Radius** | Shown unless the shape is **Box**; default `0.5`. |
| **Height** | Shown only for **Capsule**; default `2`. |
| **Size** | Shown only for **Box**; default `(1, 1, 1)`. |
| **Position** | Local position offset (default `0`). |
| **Rotation** | Local rotation offset, edited as Euler angles (identity by default). |

## Filtering

- **Content Types**: what the contact interacts with (default `Everything`).
- **Local Only**: whether the contact is local only (off by default).
- **Collision Tags**: reorderable string list. Each row has a tag picker that lists VRChat's suggested tags, with a free text field for the tag; a tag that matches no suggestion shows **Custom**. The default list is empty.

A Contact Sender has no **Allow Self** or **Allow Others** fields; those are receiver permissions.

## Gizmos

**Show Gizmos** toggles Scene view drawing (on by default). **Gizmo Color** defaults to yellow, the VRChat sender colour. The shape is drawn in the root transform's space.

## Conversion to VRCContactSender

At build the pass adds a `VRCContactSender`, copies matching fields, resolves **Root Transform** (falling back to the wrapper's transform) and removes the wrapper. If the GameObject already has any contact component (`ContactBase`), the wrapper is skipped with a non-fatal message and removed.

## Converting existing VRChat dynamics

You can convert existing VRChat dynamics components into the wrappers without waiting for a build. The component context menu on `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` and `VRCContactReceiver` offers **Convert To MAEX Phys Bone**, **Convert To MAEX Phys Bone Collider**, **Convert To MAEX Contact Sender** and **Convert To MAEX Contact Receiver**. Batch items under **GameObject &gt; Modular Avatar EX** convert every matching component under the selection: **Convert Phys Bones To MAEX**, **Convert Phys Bone Colliders To MAEX**, **Convert Contact Senders To MAEX** and **Convert Contact Receivers To MAEX**.

Conversion copies the VRChat component's values by name, converts transform references to object references, and replaces the VRChat component with the wrapper. The corresponding Root Transform Path wrapper on the GameObject, if any, is removed because the wrapper holds references directly. Conversion is refused and reported when there is nothing to convert, the object already has the wrapper, or the object is not under an avatar; transform, ignored-transform or collider references outside the avatar also refuse the conversion so they are not lost. Conversion is refused with an error when the same GameObject already has the matching MAEX wrapper.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
