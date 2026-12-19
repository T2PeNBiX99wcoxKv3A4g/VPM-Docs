# Transform and Hierarchy

This page covers the transform, hierarchy, name, scale and Animator-layer components added from the **Modular Avatar EX** menu:
Transform Lock, Transform Follower, Move To Root, Move To Root Of Reference, New Name, View Position, World Scale, Layer Index Control and MMD Layer Fix.
Most of them are added to a GameObject with **Add Component &gt; Modular Avatar EX**. The exception is **Layer Index Control**: it is an Animator state machine behaviour attached to an Animator layer's state machine, not a normal GameObject component.

Every component on this page other than Layer Index Control derives from the shared `AvatarMaexComponent`. Its inspector is drawn with UI Toolkit and the section open/closed state is stored on the component, so toggling a section can mark a prefab instance as modified. The build passes run through Modular Avatar's NDMF pipeline (`io.github.ykysnk.ModularAvatarExtensions`), and all MAEX components are removed again from the built avatar at PlatformFinish. Transform Lock and Transform Follower are editor-only helpers and have no build pass at all.

## MAEX Transform Lock

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Lock** pins the object's local position, rotation and scale in the editor. It is an `[ExecuteInEditMode]` helper that writes the transform back every update while **Lock** is on, and it does not create a runtime constraint for the avatar.

![MAEX Transform Lock inspector](/modular-avatar-extensions/transform-lock.png)

The inspector has one collapsible **Settings** section:

| Field | Purpose |
| --- | --- |
| Lock | Master switch (`isLock`). While off, the component leaves the transform alone. Turning it on makes the component enforce the values below. |
| Position | The locked local position (`lockPosition`). |
| Rotation | The locked local Euler angles (`lockRotation`). |
| Scale | The locked local scale (`lockScale`). |
| Lock Position | Per-axis switch for X, Y and Z of the position. |
| Lock Rotation | Per-axis switch for X, Y and Z of the rotation. |
| Lock Scale | Per-axis switch for X, Y and Z of the scale. |

Above the values are two buttons that operate on all selected objects as one undoable change:

- **Activate** snapshots the object's current local position, local Euler angles and local scale into the fields and sets **Lock** on.
- **Zero** resets the fields to position (0, 0, 0), rotation (0, 0, 0) and scale (1, 1, 1), and sets **Lock** on.

In the editor, `Update` only runs for scene objects with **Lock** enabled. It compares each locked axis against the target and writes the local position, rotation or scale only when they differ, so an already-locked object is not rewritten every frame. Locked rotation values are wrapped into 0–360 before comparing, because `localEulerAngles` reads back in that range; this avoids an endless write loop for negative angles.

A warning is shown under the section: *"'Transform Lock' only works in the editor. To bind a position to an avatar bone, use 'Bone Proxy' instead."* There is no build pass: the component is simply removed from the built avatar, so the locked transform is whatever the editor left on the object and no runtime behaviour remains. Use a Modular Avatar Bone Proxy or one of the constraint wrappers when the binding has to exist in the built avatar.

## MAEX Transform Follower

**Add Component &gt; Modular Avatar EX &gt; MAEX Transform Follower** keeps an object following another object's transform in the editor, with optional offsets and per-axis locks. Like Transform Lock it is an editor-only helper with no build pass.

![MAEX Transform Follower inspector](/modular-avatar-extensions/transform-follower.png)

At the top are **Activate** and **Zero**, followed by a **References** section and a collapsible **Settings** section.

| Field | Section | Purpose |
| --- | --- | --- |
| Active | References | Turns following on or off (`isActive`). When off, the object stays where it is. Default on. |
| Target | References | The object to follow (`reference`, an AvatarObjectReference resolved from the avatar root). |
| Lock | Settings | When on, the offsets stay fixed and the component keeps driving the object to them. When off, moving the object in the editor rebakes the move into the offsets, so the object stays where you placed it. |
| Position Offset | Settings | Offset from the target in the target's local space; it is rotated and scaled by the target. |
| Rotation Offset | Settings | Euler rotation offset applied on top of the target's rotation. |
| Scale Offset | Settings | Multiplier on the target's lossy (world) scale. |
| Lock Position | Settings | Per-axis switch for X, Y and Z of the position. |
| Lock Rotation | Settings | Per-axis switch for X, Y and Z of the rotation. |
| Lock Scale | Settings | Per-axis switch for X, Y and Z of the scale. |
| Position Decimal Places | Settings | Rounding decimals for position, 0–6, default 4. |
| Rotation Decimal Places | Settings | Rounding decimals for rotation, 0–6, default 4. |
| Scale Decimal Places | Settings | Rounding decimals for scale, 0–6, default 4. |

In the editor, the component runs `Update` while the object is a scene object and **Active** is on. It resolves **Target**, then applies the offsets: position is the target's `TransformPoint` of **Position Offset**, rotation is the target's rotation multiplied by the Euler **Rotation Offset**, and scale is the target's lossy scale component-wise multiplied by **Scale Offset**. Each result is rounded to its decimal setting and written only on axes whose lock is on, and only when the value actually changed. Rotation comparison uses an angular tolerance so wrapped Euler values do not dirty the scene every frame.

When **Lock** is off, the component detects that the object was moved by something else since the last apply and recomputes the offsets from the object's current world pose relative to the target. When **Lock** is on, the three offset fields are disabled in the inspector, while the lock axes and decimal sliders stay editable because they are not offsets.

The buttons behave as follows:

- **Activate** first looks for a Bone Proxy (see below), recomputes the offsets from the object's current pose relative to the target, then sets both **Active** and **Lock** on. If no target is available it returns without changing the offsets or flags.
- **Zero** zeroes the position and rotation offsets, sets scale offset to (1, 1, 1), and sets **Active** and **Lock** on.

If a `ModularAvatarBoneProxy` is present on the same object and has a target, the component's change hook copies the Bone Proxy's target into **Target** and sets the Bone Proxy's attachment mode to `AsChildKeepWorldPose`. In the inspector, the **Target** field is then hidden and an info box is shown instead: *"Bone Proxy component detected. The target will follow the Bone Proxy's target."* Otherwise the **Target** field is shown using the package's object-reference picker.

A warning is shown at the bottom: *"'Transform Follower' only works in the editor. To bind a position to an avatar bone, use 'Bone Proxy' instead."* There is no build pass; the component is removed from the built avatar, and the object simply keeps the last transform the editor gave it.

## MAEX Move To Root

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root** moves the object carrying the component directly under the avatar root while the avatar is built. The component has no editable fields.

![MAEX Move To Root inspector](/modular-avatar-extensions/move-to-root.png)

The inspector shows a read-only **New Path** field. It displays `<avatar root name>/<object name>`, and if the object also has a **MAEX New Name** component with a non-empty **New Name**, that new name is shown instead. The path is refreshed periodically while the inspector is open.

The build step runs in the **Resolving** phase, in `MoveToRootPass`, after the New Name pass and inside NDMF's `AnimatorServicesContext`. The pass finds every **Move To Root** component in the avatar, including components on inactive objects. For each one:

- If the object's parent is already the avatar root, nothing happens.
- Otherwise the pass records the object's current virtual path with `ObjectPathRemapper`, so animation clips that target the object keep following it, then reparents the object to the avatar root. The object keeps its world position.

The component itself is removed at PlatformFinish. A corresponding **Move To Root Of Reference** component is processed by the same pass (see below).

## MAEX Move To Root Of Reference

**Add Component &gt; Modular Avatar EX &gt; MAEX Move To Root Of Reference** moves the object named by its **Target** reference directly under the avatar root during the build. It can sit anywhere in the avatar; the referenced object is the one that moves.

![MAEX Move To Root Of Reference inspector](/modular-avatar-extensions/move-to-root-of-reference.png)

The inspector shows a **References** section containing:

- **Target**: the object whose parent should be moved to the avatar root, stored as an AvatarObjectReference path.
- **New Path**: a read-only preview of `<avatar root name>/<target name>` (or `None` when no target resolves).
- A help box that reads *"Choose the object that should be moved to the avatar root."* while no target is set, and *"This object will be moved to the avatar root: '{0}'"* once a target path is set, showing the reference path.

The build step is part of `MoveToRootPass` in the **Resolving** phase, after New Name and inside `AnimatorServicesContext`. For every Move To Root Of Reference component in the avatar (inactive ones included):

- An empty or missing reference path reports the **Invalid Reference Path** error and skips the component.
- The path is looked up from the avatar root with `AvatarRootTransform.Find`. If nothing is found, the **Reference Path Not Found** error is reported ("Can't find anything at path '{0}'.") and the component is skipped.
- Otherwise the referenced object's current virtual path is recorded for the animation path remapper, and that object is reparented to the avatar root.

As with Move To Root, the component is removed from the built avatar at PlatformFinish. Its reference is resolved from the recorded path, so keep the reference pointing at an object inside the avatar.

## MAEX New Name

**Add Component &gt; Modular Avatar EX &gt; MAEX New Name** renames the object during the avatar build, while keeping animation clips pointed at the renamed object.

![MAEX New Name inspector](/modular-avatar-extensions/new-name.png)

The inspector has a **Settings** section with:

- **New Name**: the name to give the object (`newName`). Its tooltip is *"The new name of this object"*. If the field is left empty, the component fills it with the object's current name when it is validated in the editor.
- **Change in Inspector**: a toggle (`changeOnInspector`) labeled **Change in Inspector**, tooltip *"Change name in inspector"*. When on, changing **New Name** in the editor also renames the scene object immediately, recorded as undo ("Change Object Name"), and marks both the object and component dirty. When off, the name only changes during the build.

Below the fields is a preview row of two disabled object fields, showing the current object, an arrow, and a second field whose label is the **New Name** value.

The build step is `NewNamePass` in the **Resolving** phase, before `MoveToRootPass` and inside `AnimatorServicesContext`. It finds every New Name component in the avatar, including inactive objects. A component whose **New Name** is empty reports *"The new name has not been set."* and is skipped. For the others, the pass first records the object's current virtual path with `ObjectPathRemapper` and then assigns the new name. Recording the path first is what lets animation clips follow the object after the rename instead of continuing to point at the old path. The component is removed at PlatformFinish.

## MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** places an object at the avatar's view position, both in the editor and during the build. It requires the VRChat SDK base package (`MAEX_VRCSDK3_BASE`); the component does not exist when that SDK is not installed.

![MAEX View Position inspector](/modular-avatar-extensions/view-position.png)

The inspector shows an error help box at the top while no avatar descriptor is assigned: *"Add an avatar descriptor to the avatar root."* The component finds the avatar descriptor itself, from the avatar root above this object, whenever it is validated in the editor; there is no descriptor field to fill in. Below it, a **Settings** section contains **Lock**, a per-axis X/Y/Z switch that decides which world-position axes follow the view position (all on by default). An info box at the bottom reads *"This object will follow the view position."*

In the editor, `Update` runs for scene objects in edit mode (not during Play Mode). If an avatar descriptor is found, it computes the avatar descriptor's `ViewPosition` in world space and moves the object's world position to it on the axes whose **Lock** bits are on, writing the transform only when it differs.

The build step is `ViewPositionPass` in the **Generating** phase, enabled only for VRChat Avatar 3.0 builds (`VRChatAvatar30`) and compiled only when the VRChat SDK base package is present. If the avatar has any View Position components but no `VRC_AvatarDescriptor` on the avatar root, it reports the **Avatar Descriptor Not Found** error and stops. Otherwise it computes the descriptor's view position and sets the world position of every View Position component's transform to that point. The per-axis **Lock** only affects the editor preview: the build writes the full world position. The component is removed at PlatformFinish.

## MAEX World Scale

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

## MAEX Layer Index Control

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

## MAEX MMD Layer Fix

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
- [Reactive Objects](./Reactive-Objects.md)
- [Dynamics](./Dynamics.md)
