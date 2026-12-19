# Overview

Modular Avatar Extensions adds extra components and a state machine behaviour for Modular Avatar avatar workflows. Most components are editor-only helpers that are converted into standard VRChat components or applied while the avatar is built, and then removed from the built avatar.

The components are available from the **Modular Avatar EX** menu in **Add Component**. The page below groups them by what they affect.

## What is included

| Area | Components | Page |
| --- | --- | --- |
| Transform & hierarchy | Transform Lock, Transform Follower, Move To Root, Move To Root Of Reference, New Name, View Position, World Scale, Layer Index Control, MMD Layer Fix | [Transform and Hierarchy](./Transform-and-Hierarchy.md) |
| Reactive objects | Param-Only Object, Local Only Object, Friends-Only Object, Preview Mode-Only Object, Turn On In Build, Turn Off In Build, Editor Only, Constraint Disabler | [Reactive Objects](./Reactive-Objects.md) |
| Constraints | Parent Constraint, Position Constraint, Rotation Constraint, Scale Constraint, Aim Constraint, Look At Constraint | [Constraints](./Constraints.md) |
| Dynamics | Phys Bone, Phys Bone Collider, Phys Bone Root Transform Path (deprecated), Phys Bone Collider Root Transform Path (deprecated), Contact Sender, Contact Receiver, Contact Sender Root Transform Path (deprecated), Contact Receiver Root Transform Path (deprecated) | [Dynamics](./Dynamics.md) |
| Avatar & rendering | Head Chop, Change Material In Build (deprecated), d4rk Avatar Optimizer Exclude | [Avatar and Rendering](./Avatar-and-Rendering.md) |
| Icons | Icon Generator, Icon Generator Of Reference, Icon Generator Target, Extra Data - With Shape Key | [Icon Generator](./Icons.md) |

## How the components work

- **Editor helpers**: components such as Transform Lock, Transform Follower, and the Icon Generator tools work in the editor and do not create runtime components.
- **Build-time wrappers**: constraints, Phys Bones, contacts, Head Chop, and HeadChop-like wrappers convert into VRChat components during the NDMF/Modular Avatar build.
- **Build-time changes**: reactive object components and build-state components (Turn On/Turn Off, New Name, Move To Root, Change Material (deprecated), and so on) modify the avatar while it is built.
- **Clean-up**: MAEX components are removed from the built avatar by default. The `DontDestroyOnBuild` option on `AvatarMaexComponent` can keep a component if needed.

The package uses Modular Avatar's NDMF build pipeline (`io.github.ykysnk.ModularAvatarExtensions`). Several features also require the VRChat SDK: avatar-only features are guarded by the VRChat Avatars SDK define, and the PhysBone/Contact/Head Chop conversions require the VRChat SDK base packages.

## Requirements

- Unity 2022.3 or newer.
- Modular Avatar (`nadena.dev.modular-avatar`), which provides NDMF.
- The VRChat SDK (`com.vrchat.base` and `com.vrchat.avatars`) for the avatar features and VRChat component conversions.
- VPM client such as ALCOM or the VPM CLI is recommended for installation.

## Dependencies

| Package | Why |
| --- | --- |
| `nadena.dev.modular-avatar` | Modular Avatar and NDMF build pipeline used to convert and apply the MAEX components. |
| `io.github.ykysnk.utils` | Reflection, editor helpers, and shared patch utilities. |
| `io.github.ykysnk.localization` | Localized inspector labels, messages, and the language picker. |
