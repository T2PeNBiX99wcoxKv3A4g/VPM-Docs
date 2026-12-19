# MAEX Phys Bone Root Transform Path (deprecated)

![MAEX Phys Bone Root Transform Path inspector](/modular-avatar-extensions/phys-bone-root-transform-path.png)

Targets a `VRCPhysBone`. In addition to **Root Transform**, it has the **Ignored Transforms** and **Colliders** object-reference lists described below, each controlled by its own toggle and applied to the referenced Phys Bone's `ignoreTransforms` and `colliders`.

## Deprecation and migration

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

## Legacy references and build behavior

All four show a **References** section with a component field (labelled **Phys Bone**, **Phys Bone Collider**, **Contact Sender** or **Contact Receiver**) and **Root Transform** (an object reference). The component field is required and shows “The required component was not found.” when nothing is assigned. When the referenced component is on the same GameObject and there is only one suitable component there, the component row is hidden automatically; when the wrapper's component field is empty it fills itself from the same GameObject.

While editing a scene object, changing the component or reference updates the referenced VRChat component's `rootTransform` immediately (as an undoable change). Clearing the reference clears the target's `rootTransform`. The Phys Bone variant additionally has **Ignored Transforms** and **Colliders** lists, each with a toggle in its list header. When a toggle is on, the list replaces the `VRCPhysBone`'s `ignoreTransforms` or `colliders` with the resolved references; when the toggle is on and the list is empty, the corresponding existing entries are cleared.

At build, **Root Transform Path** pass runs during **Generating**, after the dynamics conversion pass. For each path wrapper under the avatar it finds the assigned component (or the component of the target type on the same GameObject), falling back to a child named `APS_PB` for Avatar Pose System setups. It resolves the wrapper's path reference under the avatar root and writes the found transform to the component's `rootTransform` if it differs. Errors are reported when:

- the target component cannot be found — **Root Transform Not Found** (“Can't find a {0} component.”; check the component path);
- the wrapper has an invalid reference path — **Invalid Reference Path** (the wrapper is skipped in the build; check the root transform path);
- the path does not find an object under the avatar root — **Reference Path Not Found** (“Can't find anything at path '{0}'.”; check the root transform path).

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [MAEX Phys Bone](./Phys-Bone.md)
