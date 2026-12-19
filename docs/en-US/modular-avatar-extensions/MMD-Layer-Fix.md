# MAEX MMD Layer Fix

**Add Component &gt; Modular Avatar EX &gt; MAEX MMD Layer Fix** fixes the ordering of Modular Avatar's MMD layers and writes user-named parameters that report whether the avatar is in an MMD world. It applies only when Modular Avatar creates the MMD layers for the avatar.

![MAEX MMD Layer Fix inspector](/modular-avatar-extensions/mmd-layer-fix.png)

The inspector has two sections and a hint:

- **Behaviour**: an info box reading *"During the build, the Modular Avatar MMD Control layer and the Merge Blend Tree layer are moved to layer index 2 and 3. Missing layers are filled with dummy layers so the indices stay stable."*
- **MMD Parameters**: a reorderable list of parameter entries with an add/remove footer. Each row has a name field and a type field choosing Float, Int or Bool. The list supports the package's right-click menu (Remove, Duplicate, Move Up, Move Down). Its info box reads *"Each parameter is 1 while the avatar is not in an MMD world and 0 in one. It is added to the FX controller as a float, whatever type it is set to, because the state is written as a float curve."*
- A hint under the sections reads *"Only applies when Modular Avatar creates the MMD layers for this avatar."*

The build step is `MmdLayerFixPass`, running in the **Optimizing** phase **after Modular Avatar**, compiled and enabled only for VRChat avatars (`MAEX_VRCSDK3_AVATARS`, `VRChatAvatar30`) and using `AnimatorServicesContext`.

The pass collects every MMD Layer Fix component in the avatar, including on inactive objects. If there are none it returns. It then reads the built FX controller and searches its layers for:

- `Modular Avatar: MMD Control` (Modular Avatar's MMD control layer, whose motion clip detects the MMD world).
- `ModularAvatar: Merge Blend Tree` (Modular Avatar's merge blend tree layer).

If there is no FX controller, or neither layer is found, a non-fatal **MMD Layers Not Found** error is reported and the pass returns. Otherwise:

- **Parameters**: all parameter entries from every MMD Layer Fix component in the avatar are combined; blank names are ignored and names repeated across components are written only once. When the MMD Control layer exists, each named parameter is set in the FX controller as a **Float** with default 0 (even if its row says Int or Bool, and even if the controller already had that parameter), and a constant float curve of 1 is added to the MMD Control layer's detection motion clip(s) for that parameter. The parameter therefore reads 1 while the control layer runs and falls back to 0 in an MMD world, where Modular Avatar's layer is turned off. If the MMD Control layer has no motion clip, the non-fatal **MMD Detection Clip Not Found** error is logged and no parameters are written. If parameters are listed but the MMD Control layer is missing, the non-fatal **MMD Control Layer Not Found** error is logged.
- **Layer order**: the MMD Control layer is moved to layer index 2 when it currently sits below index 2 (index greater than 2), and the Merge Blend Tree layer is moved to index 3 when it currently sits above index 3. Where a gap has to be filled to reach those indices, the pass inserts dummy layers named `Modular Avatar EX: MMD Dummy` with their own dummy Bool parameter so the fixed indices stay stable. Layers that are already in the right order are left where they are.

The component itself is removed from the built avatar at PlatformFinish.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
