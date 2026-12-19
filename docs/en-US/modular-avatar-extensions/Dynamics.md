# Dynamics

The dynamics components are editor-time wrappers for VRChat PhysBones and Contacts. Add a wrapper to an avatar, configure it in the Inspector, and the NDMF build converts it into the matching VRChat component on the same GameObject. Wrappers keep every transform as an `AvatarObjectReference`, so references follow the objects they name while you move or edit the avatar. The wrappers themselves are removed from the built avatar.

The Phys Bone and Contact wrappers are compiled and converted only when the VRChat SDK base packages (`com.vrchat.base`, define `MAEX_VRCSDK3_BASE`) are installed, and the conversion pass runs for VRChat Avatar 3.0 builds. The conversion runs in the NDMF **Generating** phase before Modular Avatar, and colliders are converted before Phys Bones so the Phys Bone can resolve its collider list. The component values and defaults match the corresponding VRChat components, so the build copies them across by name.

The four **Root Transform Path** components are deprecated. Existing components still work at build, but they are hidden from the Add Component menu; their Inspectors offer a replacement button that moves them to the matching MAEX dynamics wrapper.

## MAEX Phys Bone

![MAEX Phys Bone inspector](/modular-avatar-extensions/phys-bone.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone**. The component builds into a `VRCPhysBone`.

At the top is **Version**, offering the VRChat PhysBone algorithm versions (`Version_1_1` is the default, `Version_1_0` is the older one). Changing it opens a warning dialog explaining that values may need to be adjusted; the dialog has **Open Documentation** and **Continue** buttons. The question mark next to Version opens the PhysBone versions documentation. Section headers also carry a **?** button that opens the matching VRChat PhysBone documentation section.

### Preview

The **Preview** section runs the Phys Bone in the editor without entering Play Mode. The button reads **Start Preview** while stopped and **Stop Preview** while running, and **Apply Position** is enabled while a preview is running. Every selected Phys Bone can be previewed together.

- **Start Preview** / **Stop Preview** starts or stops the simulation for the selected wrappers.
- While running, drag a bone in the Scene view to pull it; hold **Shift** when releasing to keep it in the pose it was dragged to.
- **Stop Preview** restores every bone to its original transform.
- **Apply Position** keeps the pose the bones are currently in as one undoable change and stops the preview.

The preview stops automatically on script reload or play mode transition.

### Transforms

| Field | What it controls |
| --- | --- |
| **Root Transform** | Object reference to the root bone of the chain. |
| **Ignore Transforms** | Reorderable list of object references excluded from the chain. |
| **Ignore Other Phys Bones** | Ignores the roots of other Phys Bones on the avatar. On by default. |
| **Endpoint Position** | Optional endpoint offset for an end bone. |
| **Multi-Child Type** | How a branch with several children is handled: **Ignore**, **First** or **Average**. |

### Forces

**Integration Type** selects **Simplified** or **Advanced**. **Pull**, **Spring**, **Stiffness**, **Gravity**, **Gravity Falloff** and **Immobile** are shown as `0`–`1` sliders with input boxes. **Immobile Type** selects **All Motion** or **World**. The default forces are Pull, Spring and Stiffness `0.2`; gravity and immobile start at `0`.

### Limits

**Limit Type** selects **None**, **Angle**, **Polar** or **Hinge**, and defaults to **None**. **Max Angle X** and **Max Angle Z** are `0`–`180` sliders that start at `45`. **Limit Rotation** and **Static Freeze Axis** are `Vector3` fields.

### Collision

**Radius** is the collision radius of the chain (default `0`). **Allow Collision** is an `AdvancedBool` with **False**, **True** and **Other**. The nested **Collision Filter** section exposes **Allow Self**, **Allow Others** and **Content Types**; it is shown when **Allow Collision** is **Other**, and the two allow toggles are additionally shown only while **Content Types** includes **Avatar**. **Content Types** offers **Nothing**, **Avatar**, **World**, **Avatar + World**, **Everything** and **Custom**.

**Colliders** is a reorderable list of object references. At build each reference is resolved to a `VRCPhysBoneColliderBase` on that object; references with no target or no collider component are skipped with a log message. Allow Collision defaults to **True** with a filter that allows self and others and all content types.

### Stretch & Squish

**Stretch Motion** is a `0`–`1` slider; **Max Stretch** is a float (default `0`); **Max Squish** is a `0`–`1` slider (default `0`).

### Grab & Pose

**Allow Grabbing** and **Allow Posing** are `AdvancedBool` fields, both **True** by default. Each has a nested filter section (**Grab Filter**, **Pose Filter**) that appears when the permission is **Other** and contains **Allow Self** and **Allow Others**. **Grab Movement** is a slider from `0` to `1` (default `0.5`), and **Snap To Hand** is a toggle (off by default).

### Options

- **Parameter**: optional Phys Bone parameter name (empty by default).
- **Is Animated**: only enable it if the bone transforms affected by this component are animated. A warning help box below the toggle reminds that leaving it off is better for performance.
- **Reset When Disabled**: resets the Phys Bone when it is disabled.

### Animatable curves

Every animatable value has a small **C** button next to it (on value rows such as Pull, Spring, Radius and Max Angle, it changes to **X** while a curve is present). Pressing **C** adds a default constant curve and shows the curve rows below; pressing **X** removes the curves. For **Limit Rotation**, three curves labelled **XYZ** are shown. An empty curve means the plain field value is used.

### Gizmos

**Show Gizmos** toggles the Scene view drawing. **Gizmo Color** defaults to white, **Bone Opacity** and **Limit Opacity** default to `0.5`. The gizmo draws the chain as the VRChat component does — bone lines, collision capsules, limit shapes and the colliders the Phys Bone uses — with the radius and limit curves applied along the chain.

### Conversion to VRCPhysBone

At build the pass adds a `VRCPhysBone` to the GameObject, copies matching fields (including **Parameter**, curves, filters and gizmo settings), resolves **Root Transform** to a transform (falling back to the wrapper's own transform if the reference resolves to nothing), resolves **Ignore Transforms**, and resolves each **Colliders** entry to a `VRCPhysBoneColliderBase`. If the resolutions leave a collider missing, the build logs a non-fatal message. If the GameObject already has a `VRCPhysBone`, the wrapper is skipped with a non-fatal message and removed.

## MAEX Phys Bone Collider

![MAEX Phys Bone Collider inspector](/modular-avatar-extensions/phys-bone-collider.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Phys Bone Collider**. The component builds into a `VRCPhysBoneCollider`.

**Root Transform** is an object reference at the top of the Inspector. The rest is split into three sections:

### Global Collision

**Global Collision** uses `AdvancedBool` values **False**, **True** and **Other** (default **False**). **Content Types** is shown when Global Collision is **Other**, and **Allow Self** / **Allow Others** are shown when it is **Other** and Content Types includes **Avatar**. Changing Global Collision away from **False** sets Content Types to **Everything**; setting it back to **False** sets it to **Nothing**. Defaults for the two allow toggles are on.

### Shape

| Field | What it controls |
| --- | --- |
| **Shape Type** | **Sphere** (default), **Capsule** or **Plane**. |
| **Radius** | Sphere or capsule radius (default `0.5`). |
| **Height** | Capsule height (default `2`). |
| **Position** | Local position offset of the shape (default `0`). |
| **Rotation** | Local rotation offset, edited as Euler angles (identity by default). |
| **Inside Bounds** | Keeps colliding bones inside the shape instead of outside it. |
| **Bones As Spheres** | Treats colliding bones as spheres rather than capsules. |

### Gizmos

**Gizmo Color** defaults to green, the VRChat collider colour. The collider shape is drawn in the Scene view using the resolved root transform, rotation offset and largest axis scale.

### Conversion to VRCPhysBoneCollider

At build the pass adds a `VRCPhysBoneCollider`, copies matching fields and resolves **Root Transform** (falling back to the wrapper's transform). If the GameObject already has a `VRCPhysBoneCollider`, the wrapper is skipped with a non-fatal message and removed.

## Root Transform Path components (deprecated)

The four **Root Transform Path** components are deprecated because the MAEX dynamics wrappers now keep every transform as an `AvatarObjectReference` themselves. Existing components still work at build, but they are hidden from the Add Component menu; replace them with the matching MAEX wrapper.

| Deprecated component | Replaced with | Referenced VRChat component |
| --- | --- | --- |
| `ModularAvatarExtensionsPhysBoneRootTransformPath` | **MAEX Phys Bone** | `VRCPhysBone` |
| `ModularAvatarExtensionsPhysBoneColliderRootTransformPath` | **MAEX Phys Bone Collider** | `VRCPhysBoneCollider` |
| `ModularAvatarExtensionsContactSenderRootTransformPath` | **MAEX Contact Sender** | `VRCContactSender` |
| `ModularAvatarExtensionsContactReceiverRootTransformPath` | **MAEX Contact Receiver** | `VRCContactReceiver` |

The Inspector shows a **Deprecated component** notice above the legacy **References** section with a **Replace with MAEX ...** button. Clicking the button replaces each selected component in one undo group:

- If the object has the matching VRChat component (`VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` or `VRCContactReceiver`), its settings and transform references are moved into the new MAEX wrapper and the VRChat component is removed.
- If the object does not have the matching VRChat component, a new MAEX wrapper with default values is created on the same GameObject.
- The path component's **Root Transform** reference becomes the wrapper's **Root Transform**. For Phys Bone, if **Ignored Transforms** or **Colliders** is enabled, its reference list replaces the wrapper's `ignoreTransforms` or `colliders` list.
- The deprecated component is removed.

The replacement button is disabled when the target object already has the matching MAEX wrapper, when the VRChat component is not under an avatar, or when the VRChat component cannot be converted because its references are outside the avatar.

All four show a **References** section with a component field (labelled **Phys Bone**, **Phys Bone Collider**, **Contact Sender** or **Contact Receiver**) and **Root Transform** (an object reference). The component field is required and shows “The required component was not found.” when nothing is assigned. When the referenced component is on the same GameObject and there is only one suitable component there, the component row is hidden automatically; when the wrapper's component field is empty it fills itself from the same GameObject.

While editing a scene object, changing the component or reference updates the referenced VRChat component's `rootTransform` immediately (as an undoable change). Clearing the reference clears the target's `rootTransform`. The Phys Bone variant additionally has **Ignored Transforms** and **Colliders** lists, each with a toggle in its list header. When a toggle is on, the list replaces the `VRCPhysBone`'s `ignoreTransforms` or `colliders` with the resolved references; when the toggle is on and the list is empty, the corresponding existing entries are cleared.

At build, **Root Transform Path** pass runs during **Generating**, after the dynamics conversion pass. For each path wrapper under the avatar it finds the assigned component (or the component of the target type on the same GameObject), falling back to a child named `APS_PB` for Avatar Pose System setups. It resolves the wrapper's path reference under the avatar root and writes the found transform to the component's `rootTransform` if it differs. Errors are reported when:

- the target component cannot be found — **Root Transform Not Found** (“Can't find a {0} component.”; check the component path);
- the wrapper has an invalid reference path — **Invalid Reference Path** (the wrapper is skipped in the build; check the root transform path);
- the path does not find an object under the avatar root — **Reference Path Not Found** (“Can't find anything at path '{0}'.”; check the root transform path).

### MAEX Phys Bone Root Transform Path

![MAEX Phys Bone Root Transform Path inspector](/modular-avatar-extensions/phys-bone-root-transform-path.png)

Targets a `VRCPhysBone`. In addition to **Root Transform**, it has the **Ignored Transforms** and **Colliders** object-reference lists described above, each controlled by its own toggle and applied to the referenced Phys Bone's `ignoreTransforms` and `colliders`.

### MAEX Phys Bone Collider Root Transform Path

![MAEX Phys Bone Collider Root Transform Path inspector](/modular-avatar-extensions/phys-bone-collider-root-transform-path.png)

Targets a `VRCPhysBoneCollider` and contains only the shared **References** section: the component field and **Root Transform**.

### MAEX Contact Sender Root Transform Path

![MAEX Contact Sender Root Transform Path inspector](/modular-avatar-extensions/contact-sender-root-transform-path.png)

Targets a `VRCContactSender` and contains only the shared **References** section.

### MAEX Contact Receiver Root Transform Path

![MAEX Contact Receiver Root Transform Path inspector](/modular-avatar-extensions/contact-receiver-root-transform-path.png)

Targets a `VRCContactReceiver` and contains only the shared **References** section.

## MAEX Contact Sender

![MAEX Contact Sender inspector](/modular-avatar-extensions/contact-sender.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Sender**. The component builds into a `VRCContactSender`. The Inspector has **Shape**, **Filtering** and **Gizmos** sections, with **?** help buttons on Shape and Filtering that open the VRChat Contacts documentation.

### Shape

| Field | Visibility and meaning |
| --- | --- |
| **Shape Type** | **Sphere** (default), **Capsule** or **Box**. |
| **Radius** | Shown unless the shape is **Box**; default `0.5`. |
| **Height** | Shown only for **Capsule**; default `2`. |
| **Size** | Shown only for **Box**; default `(1, 1, 1)`. |
| **Position** | Local position offset (default `0`). |
| **Rotation** | Local rotation offset, edited as Euler angles (identity by default). |

### Filtering

- **Content Types**: what the contact interacts with (default `Everything`).
- **Local Only**: whether the contact is local only (off by default).
- **Collision Tags**: reorderable string list. Each row has a tag picker that lists VRChat's suggested tags, with a free text field for the tag; a tag that matches no suggestion shows **Custom**. The default list is empty.

A Contact Sender has no **Allow Self** or **Allow Others** fields; those are receiver permissions.

### Gizmos

**Show Gizmos** toggles Scene view drawing (on by default). **Gizmo Color** defaults to yellow, the VRChat sender colour. The shape is drawn in the root transform's space.

### Conversion to VRCContactSender

At build the pass adds a `VRCContactSender`, copies matching fields, resolves **Root Transform** (falling back to the wrapper's transform) and removes the wrapper. If the GameObject already has any contact component (`ContactBase`), the wrapper is skipped with a non-fatal message and removed.

## MAEX Contact Receiver

![MAEX Contact Receiver inspector](/modular-avatar-extensions/contact-receiver.png)

Add with **Add Component &gt; Modular Avatar EX &gt; MAEX Contact Receiver**. The component builds into a `VRCContactReceiver`. Its Inspector has **Shape**, **Filtering**, **Receiver** and **Gizmos** sections, with **?** help buttons on the sections and on **Advanced Parameters** and **Write to Materials**, all opening the VRChat Contacts documentation.

### Shape

The shape fields behave the same as on the sender: **Shape Type** (**Sphere**, **Capsule** or **Box**), **Radius** (shown unless Box), **Height** (only Capsule), **Size** (only Box), **Position** and **Rotation**.

### Filtering

- **Content Types**: what the contact accepts (default `Everything`).
- **Allow Self** and **Allow Others**: shown only when **Content Types** includes **Avatar**; both on by default.
- **Local Only**: off by default.
- **Collision Tags**: reorderable list with the same suggested-tag picker and free text field as the sender. An empty receiver shows a warning help box: “A receiver with no collision tag does nothing.”

### Receiver

**Receiver Type** selects **Constant** (default), **OnEnter** or **Proximity**. **Parameter** names the parameter driven by the contact. An information help box under Parameter changes with the selected type:

- **Constant**: the parameter is `1` while a sender is inside the receiver, and `0` otherwise.
- **OnEnter**: when the combined velocities are above **Min Velocity**, the parameter is `1` for a single frame; otherwise `0`.
- **Proximity**: the parameter is between `0` and `1` based on closeness of a sender to the receiver's centre, using the closest sender when several are detected.

**Min Velocity** is shown only for **OnEnter** and defaults to `0.05`. **Use Face Proximity** is shown only for **Box** and is off by default; when enabled for a box, the proximity hint describes closeness to the receiver's **+Z** face instead of its centre. **Advanced Parameters** exposes the VRChat advanced parameter settings.

### Write to Materials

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

### Gizmos

**Show Gizmos** toggles the drawing (on by default). **Gizmo Color** defaults to blue, the VRChat receiver colour.

### Conversion to VRCContactReceiver

At build the pass adds a `VRCContactReceiver`, copies matching fields (including receiver type, parameter, advanced parameters and material write settings), resolves **Root Transform** (falling back to the wrapper's transform) and removes the wrapper. If the GameObject already has any contact component (`ContactBase`), the wrapper is skipped with a non-fatal message and removed.

## Converting existing VRChat dynamics

You can convert existing VRChat dynamics components into the wrappers without waiting for a build. The component context menu on `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactSender` and `VRCContactReceiver` offers **Convert To MAEX Phys Bone**, **Convert To MAEX Phys Bone Collider**, **Convert To MAEX Contact Sender** and **Convert To MAEX Contact Receiver**. Batch items under **GameObject &gt; Modular Avatar EX** convert every matching component under the selection: **Convert Phys Bones To MAEX**, **Convert Phys Bone Colliders To MAEX**, **Convert Contact Senders To MAEX** and **Convert Contact Receivers To MAEX**.

Conversion copies the VRChat component's values by name, converts transform references to object references, and replaces the VRChat component with the wrapper. The corresponding Root Transform Path wrapper on the GameObject, if any, is removed because the wrapper holds references directly. Conversion is refused and reported when there is nothing to convert, the object already has the wrapper, or the object is not under an avatar; transform, ignored-transform or collider references outside the avatar also refuse the conversion so they are not lost. Conversion is refused with an error when the same GameObject already has the matching MAEX wrapper.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Constraints](./Constraints.md)
