# MAEX Layer Index Control

**Layer Index Control** is an Animator state machine behaviour, not a GameObject component: add it through the **Add Behaviour** menu on an Animator layer's state machine rather than with **Add Component**. It moves that layer to a chosen index in the controllers the avatar build processes. Its class is a `StateMachineBehaviour`, so it is consumed and removed by its build pass rather than by the PlatformFinish component cleanup.

![MAEX Layer Index Control inspector](/modular-avatar-extensions/layer-index-control.png)

The inspector (also embedded in Unity's Animator state machine inspector when a layer's behaviour is selected) contains:

| Control | Purpose |
| --- | --- |
| Move to Top | Sets **Layer Index** to 0. |
| Move Up | Decrements **Layer Index**, stopping at 0. |
| Move Down | Increments **Layer Index**. |
| Layer Index | The layer index to move this layer to during the build (0 is the top layer). |

The three buttons record undo and apply to every selected control. The info box reads *"During the build, the animation layer this behaviour is attached to is moved to the chosen layer index."* A hint below it reads *"Attach this behaviour to the layer's state machine. Index 0 is the top layer; indices outside the layer count are clamped to the nearest valid index."*

The build step is `LayerIndexControlPass`, which runs in the **Optimizing** phase **after Modular Avatar**. It is compiled and enabled only for VRChat avatars (`MAEX_VRCSDK3_AVATARS`, `VRChatAvatar30`) and uses `AnimatorServicesContext`. For each distinct controller built by Modular Avatar:

- It scans every layer's state machine for `ModularAvatarExtensionsLayerIndexControl` behaviours. If a layer has more than one, a non-fatal **Multiple Layer Index Controls** message is logged and only the first is used.
- The requested index is clamped to the controller's valid layer range. If two controlled layers claim the same target index, the later one is skipped with a non-fatal **Duplicate Layer Index** message.
- Controlled layers are placed at their requested indices. All uncontrolled layers fill the remaining slots in their original relative order.
- Finally, every Layer Index Control behaviour is removed from the layers' state machines and destroyed, so none remain in the built controller.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
