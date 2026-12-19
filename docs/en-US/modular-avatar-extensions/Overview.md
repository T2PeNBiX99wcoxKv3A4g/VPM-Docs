# Overview

> **Disclaimer:** Modular Avatar Extensions (MAEX) is an independent, unofficial package built from scratch. The MAEX project and the Modular Avatar (MA) project are completely separate and unrelated; MAEX is not an official Modular Avatar package and is not affiliated with or endorsed by the Modular Avatar project or its authors.


Modular Avatar Extensions adds extra components and a state machine behaviour for Modular Avatar avatar workflows. Most components are editor-only helpers that are converted into standard VRChat components or applied while the avatar is built, and then removed from the built avatar.

The components are available from the **Modular Avatar EX** menu in **Add Component**. Each component has its own page; the table below links them by what they affect.

## What is included

| Area | Components |
| --- | --- |
| Transform & hierarchy | [Transform Lock](./Transform-Lock.md), [Transform Follower](./Transform-Follower.md), [Move To Root](./Move-To-Root.md), [Move To Root Of Reference](./Move-To-Root-Of-Reference.md), [New Name](./New-Name.md), [View Position](./View-Position.md), [World Scale](./World-Scale.md), [Layer Index Control](./Layer-Index-Control.md), [MMD Layer Fix](./MMD-Layer-Fix.md) |
| Reactive objects | [Param-Only Object](./Param-Only-Object.md), [Local Only Object](./Local-Only-Object.md), [Friends-Only Object](./Friends-Only-Object.md), [Preview Mode-Only Object](./Preview-Mode-Only-Object.md), [Turn On In Build](./Turn-On-In-Build.md), [Turn Off In Build](./Turn-Off-In-Build.md), [Editor Only](./Editor-Only.md), [Constraint Disabler](./Constraint-Disabler.md) (deprecated) |
| Constraints | [Parent Constraint](./Parent-Constraint.md), [Position Constraint](./Position-Constraint.md), [Rotation Constraint](./Rotation-Constraint.md), [Scale Constraint](./Scale-Constraint.md), [Aim Constraint](./Aim-Constraint.md), [Look At Constraint](./Look-At-Constraint.md) |
| Dynamics | [Phys Bone](./Phys-Bone.md), [Phys Bone Collider](./Phys-Bone-Collider.md), [Contact Sender](./Contact-Sender.md), [Contact Receiver](./Contact-Receiver.md), [Phys Bone Root Transform Path](./Phys-Bone-Root-Transform-Path.md) (deprecated), [Phys Bone Collider Root Transform Path](./Phys-Bone-Collider-Root-Transform-Path.md) (deprecated), [Contact Sender Root Transform Path](./Contact-Sender-Root-Transform-Path.md) (deprecated), [Contact Receiver Root Transform Path](./Contact-Receiver-Root-Transform-Path.md) (deprecated) |
| Avatar & rendering | [Head Chop](./Head-Chop.md), [Change Material In Build](./Change-Material-In-Build.md) (deprecated), [d4rk Avatar Optimizer Exclude](./D4Rk-Avatar-Optimizer-Exclude.md) |
| Icon Generator | [Icon Generator](./Icon-Generator.md), [Icon Generator Of Reference](./Icon-Generator-Of-Reference.md), [Icon Generator Target](./Icon-Generator-Target.md), [Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md) |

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
