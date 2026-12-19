# Installation

The package is `io.github.ykysnk.modular-avatar-extensions`, distributed through the repository at <https://t2penbix99wcoxkv3a4g.github.io/VPM/>.

Add the repository to ALCOM or the VPM CLI, then install **Modular Avatar Extensions**. Its VPM dependencies — Modular Avatar, `io.github.ykysnk.utils`, and `io.github.ykysnk.localization` — are installed automatically. Unity 2022.3 or newer is required.

The avatar features use the VRChat SDK; install `com.vrchat.base` and `com.vrchat.avatars` in the project as well (the VRChat Creator Companion or ALCOM adds them for VRChat avatar projects).

## After installing

The components appear under **Add Component &gt; Modular Avatar EX**. Categories in the menu include **Constraint** and **Reference Extra Datas**; the remaining components are directly under **Modular Avatar EX**. See [Overview](./Overview.md) for the full list and [Icon Generator](./Icons.md) or [Transform and Hierarchy](./Transform-and-Hierarchy.md) for the individual components.

- Add a component to an avatar object and configure it in the Inspector. Most components are removed from the built avatar after their effect has been applied; see each page for whether it is an editor helper, a build-time wrapper, or a build-time change.
- **Layer Index Control** is a state machine behaviour. Add it to an Animator layer's state machine from the Animator's behaviour menu.
- The build changes are applied by Modular Avatar's NDMF build pipeline. Build the avatar through Modular Avatar / NDMF as usual to see the converted result.

## Updating

Update the package from your VPM client as usual. Components and their inspector layout follow the version selected by VPM; no project assets are created by the package.
