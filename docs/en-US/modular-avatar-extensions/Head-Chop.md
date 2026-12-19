# MAEX Head Chop

![MAEX Head Chop inspector](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** adds a wrapper that stands in for VRChat's `VRCHeadChop`. It has the same settings as the VRChat component, except every target bone is stored as a Modular Avatar `AvatarObjectReference` instead of a direct `Transform` reference. That way the target keeps following the object it names while the avatar is edited or merged, and it is resolved to the real `Transform` when the avatar is built.

The component is available when the VRChat SDK base package is installed (`MAEX_VRCSDK3_BASE`).

## Inspector

- **Target Bones**: a reorderable list with add and remove buttons and multi-row selection. Each entry describes one bone to scale:
  - **Transform**: the `AvatarObjectReference` pointing at the bone to scale. The reference resolves relative to the wrapper when the avatar is built.
  - **Scale Factor**: a slider from 0 to 1 with a numeric field. `0` means the bone is fully scaled away; `1` keeps its usual scale.
  - **Apply Condition**: a popup that chooses when the entry is scaled. The choices are **Always Apply**, **VR Only**, and **Non-VR Only** (the values of `VRCHeadChop.HeadChopBone.ApplyCondition`).
- **Global Scale Factor**: a slider from 0 to 1 with a numeric field. It is applied to every targeted bone: `0` scales all targeted bones away, while `1` lets each bone's own factor decide. The default is `1`.

The Inspector also shows an info box:

> Converted into a VRC Head Chop component when the avatar is built. The transforms are references, so they follow the objects they name, and animations on this component move to the converted component.

There is no editor preview of the scaling; the effect is applied by the converted `VRCHeadChop` in the built avatar.

## Build conversion

`HeadChopConvertPass` converts every wrapper in the avatar into a `VRCHeadChop`:

- The pass runs in the NDMF **Transforming** phase, after the Modular Avatar plugin, on the VRChat Avatar 3.0 platform. Running after Modular Avatar lets a reference to an object that Modular Avatar moved or merged resolve to the object that ends up in the build.
- It finds all `ModularAvatarExtensionsHeadChop` components in the avatar hierarchy, including inactive objects.
- For each wrapper it adds a `VRCHeadChop` to the same GameObject and copies:
  - **Target Bones** at the same list positions, in order. Each entry's reference is resolved through the wrapper to a `Transform`; its **Scale Factor** and **Apply Condition** are copied. A missing entry uses scale factor `0` and **Always Apply**.
  - **Global Scale Factor** and the component's enabled state.
- The wrapper component is then destroyed, so only the `VRCHeadChop` remains in the built avatar.
- An entry whose reference cannot be resolved stays as an empty entry at the same index, so animation curves that address a target bone by index still point at the bone they animated. When any targets are missing, the build reports an informational message: **A head chop target is missing** with the detail "`<object name>`: N target(s) have no object, so they were left empty."
- Exceptions during conversion are reported with the wrapper as the context object and rethrown.

## Animation retargeting

Because the wrapper is destroyed on build, animation curves bound to `ModularAvatarExtensionsHeadChop` would otherwise drive a component that no longer exists. The pass collects every animation path of each wrapper's GameObject through the build's animator services (including paths the object was moved from), then retargets each clip used by those paths:

| Curve on `ModularAvatarExtensionsHeadChop` | Becomes on `VRCHeadChop` |
| --- | --- |
| `m_Enabled` | `m_Enabled` |
| `globalScaleFactor` | `globalScaleFactor` |
| `targetBones.Array.size` | `targetBones.Array.size` |
| `targetBones.Array.data[i].scaleFactor` | `targetBones.Array.data[i].scaleFactor` |
| `targetBones.Array.data[i].applyCondition` | `targetBones.Array.data[i].applyCondition` |
| Object reference curve on `targetBones.Array.data[i].transform` or `targetBones.Array.data[i].transform.targetObject` | Object reference curve on `targetBones.Array.data[i].transform`, with keyframe values converted from `GameObject`, `Transform`, or `Component` to `Transform` |

For each converted curve, the curve is written to the `VRCHeadChop` binding at the same object path and the original wrapper binding is cleared. Null object-reference keyframes stay null. Curves on properties without a counterpart are left untouched. Retargeting needs the build's animator services; on a build that does not provide them the wrappers are still converted, but the curves are not retargeted.

## Converting existing VRC Head Chops

You can also convert existing `VRCHeadChop` components in the other direction, into the reference-based wrapper:

- **Convert To MAEX Head Chop** in the context menu on a `VRCHeadChop` component header converts that one component.
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** converts every valid `VRCHeadChop` under the selected objects. It processes the components asynchronously, yielding between them so the editor stays responsive, and collapses the work into one undo group. On success it logs `[Modular Avatar EX] Converted N head chops to MAEX head chops.` to the console. If any were skipped, a dialog lists the count and the first ten problems, and each problem is logged as a console warning. If no valid component is found it shows a dialog saying there are no VRC Head Chop components to convert under the selection.

Conversion adds a `ModularAvatarExtensionsHeadChop` to the same GameObject, replaces each transform with an `AvatarObjectReference` to that object, copies the scale factors, apply conditions, **Global Scale Factor**, and enabled state, then destroys the old `VRCHeadChop`. It is recorded with `Undo` in a single collapsed group, so one undo restores the previous components.

A `VRCHeadChop` is converted only when all of these hold:

- It is under an avatar (otherwise the message is `'<name>' is not under an avatar.`).
- Its GameObject does not already have a `ModularAvatarExtensionsHeadChop` (otherwise `'<name>' already has a ModularAvatarExtensionsHeadChop.`).
- Every non-null target transform is the avatar root or a child of it. A target outside the avatar stops the conversion with `'<name>': The target transform <transform name> is outside the avatar.` Empty target entries stay empty at the same index.

Passing no component reports "There is nothing to convert."

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
