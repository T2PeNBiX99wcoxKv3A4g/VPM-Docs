# Overview

VRCFury Disabler (`io.github.ykysnk.vrcfury-disabler`) is an editor-only VPM package that adds fine-grained, opt-in switches to VRCFury. Each switch is a Harmony patch that disables, repairs or optimizes one specific VRCFury behavior: avatar build fixes, controller and menu rewrites, asset and physics processing, automatic upgrades, the custom progress window, and 80 individually selectable VRCFury hooks.

All **139** switches are off by default. With every switch off the package applies no Harmony patches and VRCFury behaves exactly as native.

> **Disclaimer:** If you use and enable any feature of VRCFury Disabler, do not report issues to the official VRCFury maintainers. Disable all features before reporting. Every feature can be turned off.

## What is included

The Unity UI groups the switches into seven cards, in this order:

| Card | UI group | Switches | What it covers |
| --- | --- | ---: | --- |
| Progress Window | `window` | 1 | Replaces VRCFury's custom build progress popup with Unity's native progress bar and Console log. |
| Optimization | `optimize` | 10 | Performance-only patches for slow builds and editor overhead; the built output should match native VRCFury. |
| Fixes | `fixes` | 4 | Logic fixes and narrower skip switches for edge cases. |
| Avatar Structure | `avatar` | 14 | Structural avatar fixes VRCFury applies while building. |
| Controllers & Animations | `controllers` | 12 | Controller, parameter, blend tree and menu rewriting. |
| Menu, Assets & Physics | `assets` | 8 | Menu icons, textures, audio, physics, gizmos and SPS menu moves. |
| Auto Upgrades & Hooks | `hooks` | 90 | 10 automatic upgrade/startup switches plus 80 per-hook switches. |

The counts total **139** switches. **83** of them show the red "Requires a script reload to take effect." hint: the 80 per-hook switches and `sane_unity_settings`, `playmode_settings` and `keep_editoronly_longer`.

## How these pages are organized

- [Installation](./Installation.md) explains how to add the package, its requirements and where settings are stored.
- [Interface](./Interface.md) describes the window, the Preferences page, the cards, the toggle rows and the Select all / Deselect all buttons.
- [Reloading](./Reloading.md) explains the reload banner, pending reload detection and why 83 switches need a script reload.
- Every one of the 139 switches has its own page, grouped in the sidebar and below like the Unity cards. The 80 per-hook switches are split into eight documentation subgroups (Av3Emulator, other packages, VRChat SDK UI, Unity editor UI, VRChat SDK avatars, VRChat SDK worlds, Unity editor and VRCFury build) so the sidebar stays readable; in Unity they all live in the single **Auto Upgrades & Hooks** card.

Each switch page has the same structure: what VRCFury does natively, what happens when the switch is enabled (and that disabling it restores native behavior), the impact and risks, when to use it, a technical details table (toggle ID and `EditorPrefs` key, UI card, default state, reload requirement, patch file, patch class, patched VRCFury class and method, patch type) and links to related switches in the same group.

## Dependencies

| Package | Minimum version | Why |
| --- | --- | --- |
| `io.github.ykysnk.utils` | `1.8.0` | `PatchLoader`, `Patch<T>` / `PatchMethod<T>`, reflection helpers and logging used by the patch loader. |
| `io.github.ykysnk.localization` | `1.1.0` | Localized window text, the header language picker and live text binding. |
| `com.vrcfury.vrcfury` | `1.1384.0` | The package being patched. Targets are resolved by reflection by full type and method name; VRCFury assemblies are never referenced at compile time. |

All three are VPM dependencies and are installed automatically with the package. Unity 2022.3 or newer is required. See [Installation](./Installation.md) for details.

## All switches

### Progress Window (`window`)

- [Disable VRCFury progress window](./Progress-Window-Rewrite.md)

### Optimization (`optimize`)

- [Optimize controller name deduplication](./Optimize-Controller-Name-Dedup.md)
- [Disable animation binding report](./Disable-Animation-Binding-Report.md)
- [Optimize progress updates](./Optimize-Progress-Updates.md)
- [Optimize type component lookups](./Optimize-Get-Component.md)
- [Optimize shader property cache](./Optimize-Shader-Property-Cache.md)
- [Optimize pre-save verification](./Optimize-PreSave-Verifier.md)
- [Optimize menu path splitting](./Optimize-Menu-Path-Split.md)
- [Optimize generated asset filenames](./Optimize-Asset-Filename.md)
- [Optimize gizmo selection updates](./Optimize-Gizmo-Selection.md)
- [Optimize blendshape name lists](./Optimize-Blendshape-Names.md)

### Fixes (`fixes`)

- [Keep Gesture parameter layers in Gesture](./Fix-Gesture-Parameter-Layers.md)
- [Fix duplicate avatar debug hashes](./Fix-Debug-HashSet.md)
- [Fix .dup. menu folder parsing](./Fix-Menu-Dup-Folder.md)
- [Only move SPS menus when SPS is used](./SPS-Menu-Move-Only-When-Used.md)

### Avatar Structure (`avatar`)

- [Disable Gesture/FX layer moving](./Gesture-FX-Layer-Move.md)
- [Disable mask and base layer auto-fix](./Mask-Base-Fix.md)
- [Disable automatic object renaming](./Animation-Safe-Rename.md)
- [Disable prefab override reverting](./Prefab-Override-Revert.md)
- [Disable extra avatar removal](./Remove-Extra-Descriptors.md)
- [Disable Animator auto-fix](./Fix-Invalid-Animator.md)
- [Disable default Additive removal](./Remove-Default-Controllers.md)
- [Disable humanoid hips fix](./Fix-Humanoid-Hips.md)
- [Disable invalid layer array fix](./Fix-Invalid-Layers.md)
- [Disable unset playable layer filling](./Fill-Unset-Playable-Layers.md)
- [Disable empty animation cleanup](./Cleanup-Empty-Layers.md)
- [Disable Write Defaults repair](./Fix-Write-Defaults.md)
- [Disable controller parameter fix](./Fix-Bad-Controller-Params.md)
- [Disable duplicate controller renaming](./Unique-Controller-Names.md)

### Controllers & Animations (`controllers`)

- [Disable AAP parameter unsyncing](./Unsync-AAP-Parameters.md)
- [Disable VRChat global unsyncing](./Unsync-VRC-Globals.md)
- [Disable local-only driver splitting](./Local-Synced-Drivers.md)
- [Disable animation tree flattening](./Flatten-Trees.md)
- [Disable Layer to Tree optimizing](./Layer-To-Tree.md)
- [Disable weighted AAP protection](./Fix-Partially-Weighted-Aaps.md)
- [Disable blend tree length fix](./Fix-Tree-Length.md)
- [Disable empty motion filling](./Fix-Empty-Motion.md)
- [Disable descriptor blendshape separation](./Separate-Descriptor-Blendshapes.md)
- [Disable Action conflict resolver](./Action-Conflict-Resolver.md)
- [Disable tracking conflict resolver](./Tracking-Conflict-Resolver.md)
- [Disable menu sorting and cleanup](./Finalize-Menu.md)

### Menu, Assets & Physics (`assets`)

- [Disable PhysBone animation enabling](./Fix-Animated-Physbones.md)
- [Disable particle system fix](./Fix-Particle-Systems.md)
- [Disable avatar audio fix](./Fix-Audio.md)
- [Disable menu icon optimization](./Fix-Menu-Icon-Textures.md)
- [Disable mipmap streaming fix](./Fix-Mipmap-Streaming.md)
- [Disable debug parameter adding](./Add-Debug-Parameter.md)
- [Disable added gizmo hiding](./Hide-Annoying-Gizmos.md)
- [Disable SPS menu moving](./SPS-Menu-Move.md)

### Auto Upgrades & Hooks (`hooks`)

#### General switches

- [Disable parameter compressor](./Parameter-Compressor.md)
- [Disable VRCConstraint upgrade](./Upgrade-To-VRC-Constraints.md)
- [Disable SPS haptics upgrade](./Auto-Upgrade-SPS.md)
- [Disable bounding box fix](./Bounding-Box-Fix.md)
- [Disable descriptor collider fix](./Original-Contacts-Fix.md)
- [Disable temp build cleanup](./Avatar-Preprocess-Cleanup.md)
- [Disable SDK warning suppression](./Suppress-SDK-Warnings.md)
- [Disable Unity settings changes](./Sane-Unity-Settings.md)
- [Disable play mode setting changes](./Playmode-Settings.md)
- [Disable EditorOnly removal deferral](./Keep-Editoronly-Longer.md)

#### Hooks · Av3Emulator (`hook-av3`)

- [Disable Av3Emu advanced contacts fix](./Hook-Av3Emu-Advanced-Contacts-Fix.md)
- [Disable Av3Emu sync time fix](./Hook-Av3Emu-Sync-Time-Fix.md)

#### Hooks · Other packages (`hook-other`)

- [Disable Gesture Manager player ID override fix](./Hook-Disable-Gesture-Manager-Player-ID.md)
- [Disable Gesture Manager advanced contacts fix](./Hook-Fix-Gesture-Manager-Advanced-Contacts.md)
- [Disable Thry auto-anchor guard](./Hook-Thry-Auto-Anchor.md)
- [Disable Wholesome SPS Configurator UI fix](./Hook-Wholesome-SPS-Configurator.md)
- [Disable CommonTXL player limit fix](./Hook-Fix-TXL-Player-Limit.md)
- [Disable Block upload callbacks during test builds](./Hook-Disable-Plugins-When-Not-Uploading.md)
- [Disable AudioLink Play Mode refresh](./Hook-Audio-Link-Play-Mode-Refresh.md)

#### Hooks · VRChat SDK UI (`hook-sdk-ui`)

- [Disable SDK control panel in Play Mode](./Hook-Allow-SDK-Control-Panel-In-Play-Mode.md)
- [Disable SDK builder tab default](./Hook-Default-To-Builder-Tab.md)
- [Disable Hide Unity 2022 recommendation](./Hook-Hide-Unity-2022-Recommendation.md)
- [Disable Hide generated XR settings](./Hook-Hide-XR-Settings.md)
- [Disable Expression parameter inspector fix](./Hook-Fix-Expression-Parameter-Inspector.md)
- [Disable SDK inspector saving fix](./Hook-Fix-Inspector-Saving.md)
- [Disable Layer mask undo fix](./Hook-Fix-Layer-Mask-Undo.md)
- [Disable Destroyed avatar selector fix](./Hook-Fix-Destroyed-Avatar-Selector-Entries.md)
- [Disable Test upload thumbnail error fix](./Hook-Fix-Test-Upload-Thumbnail-Error.md)
- [Disable Contact receiver inspector refresh](./Hook-Refresh-Contact-Receiver-Inspector.md)
- [Disable Remove dead SDK editors](./Hook-Remove-Dead-Editors.md)
- [Disable Skip TMP Essentials prompt](./Hook-Skip-TMP-Essentials-Prompt.md)
- [Disable Suppress blueprint warning](./Hook-Suppress-Blueprint-Warning.md)
- [Disable SDK validator platform fix](./Hook-Fix-VRCSDK-Validator-Wrong-Platform.md)
- [Disable Unowned avatar clear crash fix](./Hook-Abort-After-Clearing-Unowned-Avatar.md)
- [Disable Allow missing Animator error fix](./Hook-Allow-Missing-Animator.md)

#### Hooks · Unity editor UI (`hook-unity-ui`)

- [Disable VRCFury editor menus](./Hook-Editor-Menu.md)
- [Disable Avatar Add Component menu cleanup](./Hook-Avatar-Component-Menu.md)
- [Disable Compact collapsed inspector headers](./Hook-Compact-Collapsed-Inspector-Headers.md)
- [Disable Cache BlendTree editor ranges](./Hook-Cache-Blend-Tree-Editor-Parameter-Ranges.md)
- [Disable Animator layer scroll fix](./Hook-Fix-Animator-Layer-Scroll.md)
- [Disable BlendTree parameter sync optimization](./Hook-Fix-Blend-Tree-Parameter-Sync.md)
- [Disable Focus Project on asset ping](./Hook-Focus-Project-On-Asset-Ping.md)
- [Disable InputField validate during refresh fix](./Hook-Input-Field-On-Validate-During-Refresh.md)
- [Disable Open sub-asset clip in Animation window](./Hook-Open-Animation-Clip.md)
- [Disable Prevent state drag in live link](./Hook-Prevent-State-Drag-In-Live-Link.md)
- [Disable Release disposed list binding fix](./Hook-Release-Disposed-List-Binding.md)
- [Disable SPS selection outline filter](./Hook-SPS-Selection-Outline.md)
- [Disable Animator preview in Play Mode fix](./Hook-Fix-Animator-Preview-Breaking-In-Play-Mode.md)
- [Disable Duplicate Animator window fix](./Hook-Fix-Dup-Animator-Window.md)

#### Hooks · VRChat SDK avatars (`hook-sdk-avatar`)

- [Disable Unity constraint auto-conversion](./Hook-Constraint-Upgrade.md)
- [Disable Cache dynamics parameter lookup](./Hook-Cache-Dynamics-Parameter-Lookup.md)
- [Disable Disable collider update in Play Mode](./Hook-Disable-Collider-Update-In-Play-Mode.md)
- [Disable Collider mirroring fix](./Hook-Fix-Collider-Mirroring.md)
- [Disable Contact manager stopwatch null fix](./Hook-Fix-Contact-Manager-Stopwatch-Null.md)
- [Disable Contact performance EditorOnly filter](./Hook-Fix-Contact-Performance-Stats.md)
- [Disable Contact race crash fix](./Hook-Fix-Contacts-Crash.md)
- [Disable Material contact player ID fix](./Hook-Fix-Material-Contact-Player-Ids.md)
- [Disable Animator not playing warning fix](./Hook-Fix-Not-Playing-Warning.md)
- [Disable Overlapping contact receiver fix](./Hook-Fix-Overlapping-Contact-Receiver.md)
- [Disable Pending contact receiver fix](./Hook-Fix-Pending-Contact-Receiver.md)
- [Disable Dynamics first-play reset fix](./Hook-Fix-VRC-Dynamics-Not-Working.md)
- [Disable Non-English locale crash fix](./Hook-Fix-VRCSDK-NonEnglish-Locale-Crash.md)
- [Disable Stop SDK SaveAssets on domain reload](./Hook-Fix-VRCSDK-Saving-Everything-On-Domain-Reload.md)
- [Disable XR settings saving fix](./Hook-Fix-XR-Settings-Saving.md)
- [Disable Suppress Amplitude errors](./Hook-Suppress-Amplitude-Errors.md)
- [Disable SDK validation whitelist](./Hook-Whitelist-Patch.md)
- [Disable Parallel import settings fix](./Hook-Fix-Parallel-Import-Settings.md)

#### Hooks · VRChat SDK worlds (`hook-sdk-world`)

- [Disable Restore Udon materials for Play Mode](./Hook-Restore-Udon-Materials-For-Play-Mode.md)
- [Disable ClientSim EditorOnly cleanup timing fix](./Hook-ClientSim-Destroy-Editor-Only-From-Start.md)
- [Disable ClientSim networking reset fix](./Hook-ClientSim-Networking-Utilities-Reset.md)
- [Disable ClientSim player storage save gate](./Hook-ClientSim-Player-Object-Storage-Save-Gate.md)
- [Disable Disable UdonBehaviour OnDisable in teardown](./Hook-Disable-Udon-Behaviour-On-Disable-Outside-Playmode.md)
- [Disable World build flag on Build and Reload](./Hook-Fix-Build-And-Reload-Doesnt-Set-Build-Flag.md)
- [Disable Speed up UdonSharp upgrades](./Hook-Speed-Up-UdonSharp-Upgrades.md)
- [Disable Suppress Udon console spam](./Hook-Suppress-Udon-Console-Spam.md)
- [Disable UdonSharp script creation path fix](./Hook-UdonSharp-Create-Script-Save-Panel.md)
- [Disable UdonSharp inspector first-draw fix](./Hook-UdonSharp-Inspector-First-Draw-Fix.md)
- [Disable Udon serialization null crash fix](./Hook-Value-Cannot-Be-Null-Fix.md)

#### Hooks · Unity editor (`hook-unity`)

- [Disable Disable prefab Auto-Save](./Hook-Disable-Auto-Save.md)
- [Disable Block conflicting package imports](./Hook-Do-Not-Import-Bad-Packages.md)
- [Disable Editor font atlas fix](./Hook-Fix-Editor-Font-Atlas.md)
- [Disable Fix missing VRCFury scripts](./Hook-Fix-Missing-Scripts.md)
- [Disable Null transform access warning fix](./Hook-Fix-Null-Transform-Access-Array-Warning.md)
- [Disable Unity wake-up exception fix](./Hook-Fix-Unity-Wake-Up-Exception.md)
- [Disable Skip postprocessors for VRCFury writes](./Hook-Skip-Asset-Postprocessors-For-Vrcf-Asset-Writes.md)

#### Hooks · VRCFury build (`hook-build`)

- [Disable Prefab fix before SDK clone](./Hook-Prefab-Fix.md)
- [Disable Run preprocessors only once](./Hook-Run-Preprocessors-Only-Once-Patch.md)
- [Disable Log avatar preprocessor timings](./Hook-Log-Avatar-Preprocessors.md)
- [Disable Prevent debug component deletion](./Hook-Prevent-Component-Deletion.md)
- [Disable Upload-finish callback cleanup](./Hook-When-Blueprint-ID-Ready.md)
