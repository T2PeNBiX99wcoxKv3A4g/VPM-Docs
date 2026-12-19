# MAEX Contact Receiver

![MAEX Contact Receiver inspector](/modular-avatar-extensions/contact-receiver.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver**. The component builds into a `VRCContactReceiver`. Its Inspector has **Shape**, **Filtering**, **Receiver** and **Gizmos** sections, with **?** help buttons on the sections and on **Advanced Parameters** and **Write to Materials**, all opening the VRChat Contacts documentation.

## Shape

The shape fields behave the same as on the sender: **Shape Type** (**Sphere**, **Capsule** or **Box**), **Radius** (shown unless Box), **Height** (only Capsule), **Size** (only Box), **Position** and **Rotation**.

## Filtering

- **Content Types**: what the contact accepts (default `Everything`).
- **Allow Self** and **Allow Others**: shown only when **Content Types** includes **Avatar**; both on by default.
- **Local Only**: off by default.
- **Collision Tags**: reorderable list with the same suggested-tag picker and free text field as the sender. An empty receiver shows a warning help box: “A receiver with no collision tag does nothing.”

## Receiver

**Receiver Type** selects **Constant** (default), **OnEnter** or **Proximity**. **Parameter** names the parameter driven by the contact. An information help box under Parameter changes with the selected type:

- **Constant**: the parameter is `1` while a sender is inside the receiver, and `0` otherwise.
- **OnEnter**: when the combined velocities are above **Min Velocity**, the parameter is `1` for a single frame; otherwise `0`.
- **Proximity**: the parameter is between `0` and `1` based on closeness of a sender to the receiver's centre, using the closest sender when several are detected.

**Min Velocity** is shown only for **OnEnter** and defaults to `0.05`. **Use Face Proximity** is shown only for **Box** and is off by default; when enabled for a box, the proximity hint describes closeness to the receiver's **+Z** face instead of its centre. **Advanced Parameters** exposes the VRChat advanced parameter settings.

## Write to Materials

**Write to Materials** is off by default. When enabled, the Inspector shows:

- **Target Renderers**: the renderers written to (the VRChat component limits this to four).
- **Write Matching Tag Bitflags**: toggles writing matching tag bitflags.
- **Shader Parameter Override**: optional shader parameter name.
- A hint explaining the shader declaration, followed by the declaration text:

```
#include "Packages/com.vrchat.base/ShaderLibrary/VRCContacts.cginc"

VRC_CONTACT_DECLARE(name);
```

`name` is the shader parameter override when set, otherwise **Parameter**, otherwise `parameter`. **Copy to Clipboard** copies the declaration.

At the bottom of the Receiver section, an information box notes that the parameter does not need to be a synced parameter of `VRCExpressionParameters`; it is already updated locally and remotely. If you do use a synced parameter, enable **Local Only**.

## Gizmos

**Show Gizmos** toggles the drawing (on by default). **Gizmo Color** defaults to blue, the VRChat receiver colour.

## Conversion to VRCContactReceiver

At build the pass adds a `VRCContactReceiver`, copies matching fields (including receiver type, parameter, advanced parameters and material write settings), resolves **Root Transform** (falling back to the wrapper's transform) and removes the wrapper. If the GameObject already has any contact component (`ContactBase`), the wrapper is skipped with a non-fatal message and removed.

## Converting existing VRChat dynamics

You can convert existing VRChat dynamics components into the wrappers without waiting for a build. The component context menu on `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` and `VRCContactReceiver` offers **Convert To MAEX Phys Bone**, **Convert To MAEX Phys Bone Collider**, **Convert To MAEX Contact Sender** and **Convert To MAEX Contact Receiver**. Batch items under **GameObject &gt; Modular Avatar EX** convert every matching component under the selection: **Convert Phys Bones To MAEX**, **Convert Phys Bone Colliders To MAEX**, **Convert Contact Senders To MAEX** and **Convert Contact Receivers To MAEX**.

Conversion copies the VRChat component's values by name, converts transform references to object references, and replaces the VRChat component with the wrapper. The corresponding Root Transform Path wrapper on the GameObject, if any, is removed because the wrapper holds references directly. Conversion is refused and reported when there is nothing to convert, the object already has the wrapper, or the object is not under an avatar; transform, ignored-transform or collider references outside the avatar also refuse the conversion so they are not lost. Conversion is refused with an error when the same GameObject already has the matching MAEX wrapper.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
