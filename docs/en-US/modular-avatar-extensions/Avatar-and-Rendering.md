# Avatar and Rendering

Modular Avatar Extensions includes avatar and rendering helpers in the **Modular Avatar EX** menu under **Add Component**. They are build-time helpers: you add a component to an avatar object, configure it in the Inspector, and the effect is applied when the avatar is built through Modular Avatar's NDMF pipeline.

| Component | Menu item | Availability |
| --- | --- | --- |
| Head Chop | **Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** | VRChat SDK base (`com.vrchat.base`) |
| Change Material In Build | **Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** | Always available |
| GPU Instancing | **Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** | VRChat Avatars SDK (`com.vrchat.avatars`) for the build pass |
| d4rk Avatar Optimizer Exclude | **Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** | d4rk Avatar Optimizer (`d4rkpl4y3r.d4rkavataroptimizer`) installed |

All four components derive from `AvatarMaexComponent`, which is marked `INDMFEditorOnly`, and each component is marked `[DisallowMultipleComponent]`. The package's final build step removes these components from the built avatar unless the component opts out with `DontDestroyOnBuild` (only d4rk Avatar Optimizer Exclude does among these four). The Inspectors use the package's UI Toolkit layout and follow the language selected in the package's language picker.

## MAEX Head Chop

![MAEX Head Chop inspector](/modular-avatar-extensions/head-chop.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Head Chop** adds a wrapper that stands in for VRChat's `VRCHeadChop`. It has the same settings as the VRChat component, except every target bone is stored as a Modular Avatar `AvatarObjectReference` instead of a direct `Transform` reference. That way the target keeps following the object it names while the avatar is edited or merged, and it is resolved to the real `Transform` when the avatar is built.

The component is available when the VRChat SDK base package is installed (`MAEX_VRCSDK3_BASE`).

### Inspector

- **Target Bones**: a reorderable list with add and remove buttons and multi-row selection. Each entry describes one bone to scale:
  - **Transform**: the `AvatarObjectReference` pointing at the bone to scale. The reference resolves relative to the wrapper when the avatar is built.
  - **Scale Factor**: a slider from 0 to 1 with a numeric field. `0` means the bone is fully scaled away; `1` keeps its usual scale.
  - **Apply Condition**: a popup that chooses when the entry is scaled. The choices are **Always Apply**, **VR Only**, and **Non-VR Only** (the values of `VRCHeadChop.HeadChopBone.ApplyCondition`).
- **Global Scale Factor**: a slider from 0 to 1 with a numeric field. It is applied to every targeted bone: `0` scales all targeted bones away, while `1` lets each bone's own factor decide. The default is `1`.

The Inspector also shows an info box:

> Converted into a VRC Head Chop component when the avatar is built. The transforms are references, so they follow the objects they name, and animations on this component move to the converted component.

There is no editor preview of the scaling; the effect is applied by the converted `VRCHeadChop` in the built avatar.

### Build conversion

`HeadChopConvertPass` converts every wrapper in the avatar into a `VRCHeadChop`:

- The pass runs in the NDMF **Transforming** phase, after the Modular Avatar plugin, on the VRChat Avatar 3.0 platform. Running after Modular Avatar lets a reference to an object that Modular Avatar moved or merged resolve to the object that ends up in the build.
- It finds all `ModularAvatarExtensionsHeadChop` components in the avatar hierarchy, including inactive objects.
- For each wrapper it adds a `VRCHeadChop` to the same GameObject and copies:
  - **Target Bones** at the same list positions, in order. Each entry's reference is resolved through the wrapper to a `Transform`; its **Scale Factor** and **Apply Condition** are copied. A missing entry uses scale factor `0` and **Always Apply**.
  - **Global Scale Factor** and the component's enabled state.
- The wrapper component is then destroyed, so only the `VRCHeadChop` remains in the built avatar.
- An entry whose reference cannot be resolved stays as an empty entry at the same index, so animation curves that address a target bone by index still point at the bone they animated. When any targets are missing, the build reports an informational message: **A head chop target is missing** with the detail "`<object name>`: N target(s) have no object, so they were left empty."
- Exceptions during conversion are reported with the wrapper as the context object and rethrown.

### Animation retargeting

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

### Converting existing VRC Head Chops

You can also convert existing `VRCHeadChop` components in the other direction, into the reference-based wrapper:

- **Convert To MAEX Head Chop** in the context menu on a `VRCHeadChop` component header converts that one component.
- **GameObject &gt; Modular Avatar EX &gt; Convert Head Chops To MAEX** converts every valid `VRCHeadChop` under the selected objects. It processes the components asynchronously, yielding between them so the editor stays responsive, and collapses the work into one undo group. On success it logs `[Modular Avatar EX] Converted N head chops to MAEX head chops.` to the console. If any were skipped, a dialog lists the count and the first ten problems, and each problem is logged as a console warning. If no valid component is found it shows a dialog saying there are no VRC Head Chop components to convert under the selection.

Conversion adds a `ModularAvatarExtensionsHeadChop` to the same GameObject, replaces each transform with an `AvatarObjectReference` to that object, copies the scale factors, apply conditions, **Global Scale Factor**, and enabled state, then destroys the old `VRCHeadChop`. It is recorded with `Undo` in a single collapsed group, so one undo restores the previous components.

A `VRCHeadChop` is converted only when all of these hold:

- It is under an avatar (otherwise the message is `'<name>' is not under an avatar.`).
- Its GameObject does not already have a `ModularAvatarExtensionsHeadChop` (otherwise `'<name>' already has a ModularAvatarExtensionsHeadChop.`).
- Every non-null target transform is the avatar root or a child of it. A target outside the avatar stops the conversion with `'<name>': The target transform <transform name> is outside the avatar.` Empty target entries stay empty at the same index.

Passing no component reports "There is nothing to convert."

## MAEX Change Material In Build

![MAEX Change Material In Build inspector](/modular-avatar-extensions/change-material-in-build.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX Change Material In Build** replaces materials on a `Renderer` while the avatar is built. Place the component on the same GameObject as the `Renderer` whose materials you want to change; the component looks up the `Renderer` on its own object.

The Inspector shows a reorderable list of material changes (`MaterialChangeData` entries) with add and remove buttons at the bottom. Each entry has two rows:

- **Slot picker**: a dropdown listing the material slots of the target `Renderer`, formatted as `Element 0: <material name>` (or `Element 0: Empty` for a slot with no material). The closed field shows the selected slot as `Element 0`. Choosing a slot also fills the preview field next to it with the material currently in that slot. The underlying data stores the slot index (`MaterialIndex`).
- **Set Material To**: an Object field for the replacement `Material` asset (scene objects are not allowed). This is stored as the entry's `Material`.
- Between them, a read-only Object field shows the material currently assigned to the selected slot as a preview.

If no `Renderer` is found on the same object, each entry shows the warning **Renderer is not assigned or found in the target component.** The component keeps a cached `Renderer` reference that is refreshed when the component is validated. In a prefab override comparison, where the custom UI is not available, each entry falls back to its plain stored slot index and material fields.

### Build pass

`ChangeMaterialInBuildPass` applies the changes during the MAEX plugin's **Generating** phase (the plugin runs on all platforms; this phase is before Modular Avatar's **Transforming** phase):

- It finds every `ModularAvatarExtensionsChangeMaterialInBuild` in the avatar hierarchy, including inactive objects, and logs how many it found.
- For each component it gets the `Renderer` on the same GameObject with `GetComponent<Renderer>()`. If there is none, it reports a non-fatal error and skips that component:
  - **Renderer Not Found**: "The change material in build component has no renderer on its object." The hint is "Put the component on the object that has the renderer you want to change."
- It reads the renderer's `sharedMaterials` once and deduplicates the entries by slot index, comparing `MaterialChangeData` by `MaterialIndex` only. When the list has more than one entry for the same slot, only the first entry for that slot is used.
- An entry whose index is below `0` or at or beyond the number of material slots is reported as a non-fatal error. Only the first invalid entry is reported, and valid entries are still applied:
  - **Material Index Out Of Range**: "Material index {0} is out of range: the renderer has {1} material slots." with `{0}` filled by the index and `{1}` by the slot count. The hint is "Pick a slot the renderer has, or add the material to it first."
- Each valid entry writes its replacement material into the shared material array at the entry's index. An entry left with no replacement material clears that slot to no material. The updated array is written back with `renderer.sharedMaterials`, so the built avatar's renderer uses the replacements; the project's source assets and the scene renderer outside the build are not modified.

## MAEX GPU Instancing

![MAEX GPU Instancing inspector](/modular-avatar-extensions/gpu-instancing.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX GPU Instancing** turns GPU instancing on for the materials the avatar uses when the avatar is built. The component has no settings. One component anywhere in the avatar applies to the whole avatar, including one on an inactive object; it does not need to be on a renderer or on any particular object.

The Inspector shows a **Behaviour** section with an info box:

> When the avatar is built, every material it uses is replaced by a copy with GPU instancing on. Materials an animation switches to are covered too, and materials that already have instancing are left as they are.

Below it is a hint:

> One of these anywhere in the avatar applies to the whole avatar.

### Build pass

The build work is implemented by `GpuInstancingPass`, which is compiled only when the VRChat Avatars SDK is installed (`MAEX_VRCSDK3_AVATARS`), runs on the VRChat Avatar 3.0 platform, and uses the build's animator services (`AnimatorServicesContext`):

- If the avatar contains no `ModularAvatarExtensionsGpuInstancing` component anywhere in its hierarchy (inactive objects included), the pass returns without changing anything.
- Otherwise it visits every `Renderer` under the avatar, including inactive ones, and looks at each entry in `renderer.sharedMaterials`. Materials are resolved through a cache keyed by the source material, so a material used by several slots, renderers, or clips maps to a single replacement:
  - `null` slots stay `null`.
  - A material that already has `enableInstancing` set to `true` is used as it is; it is not copied or modified.
  - Any other material is copied with `new Material(material) { enableInstancing = true }`. The copy is registered with the build asset saver and replaces the original on the renderer.
- Because a material is a project asset shared with everything else that uses it, the original is left untouched; only the copy is used by the built avatar.
- Animation clips are covered too. The pass resolves every `Material` referenced by an object-reference curve in the build's animation index, including materials that appear only in clips and are not on any renderer, and then rewrites those curves so material swaps in animations point at the copy rather than the original.

## MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude inspector](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** marks the object it is on so d4rk Avatar Optimizer does not optimize it. The component, its Inspector, and its patch are compiled only when the d4rk Avatar Optimizer package (`d4rkpl4y3r.d4rkavataroptimizer`) is installed in the project, which defines `MAEX_D4RK_AVATAR_OPTIMIZER`. The component has no settings.

Its Inspector shows a single info box:

> This object will be excluded from d4rk Avatar Optimizer.

### How the exclusion works

- The package registers a Harmony patch, `D4RkAvatarOptimizerPatches`, through its Harmony patch loader `Loader` (qualified name `io.github.ykysnk.modular-avatar-extensions.patches`, display name **Modular Avatar Extensions Patches**). The patch is loaded only when `MAEX_D4RK_AVATAR_OPTIMIZER` is defined.
- The patch prefixes `d4rkAvatarOptimizer.GetAllExcludedTransforms`. If the optimizer's cached exclusion set (its `cache_GetAllExcludedTransforms` field) already exists, the patch returns that cache. Otherwise it calls the original method through a reverse patch, then finds every `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` under the optimizer's transform, including on inactive objects, and adds each component's `Transform` and all of its descendants to the exclusion set before returning it.
- Because every descendant of the marked object is added as well, placing the component on the highest object you want kept excludes that object and everything below it.
- Unlike the other components on this page, `ModularAvatarExtensionsD4RkAvatarOptimizerExclude` overrides `DontDestroyOnBuild` to return `true`, so the package's clean-up step at the end of the build does not remove it.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
- [Icon Generator](./Icons.md)
