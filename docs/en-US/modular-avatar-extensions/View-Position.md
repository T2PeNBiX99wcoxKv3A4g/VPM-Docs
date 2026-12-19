# MAEX View Position

**Add Component &gt; Modular Avatar EX &gt; MAEX View Position** places an object at the avatar's view position, both in the editor and during the build. It requires the VRChat SDK base package (`MAEX_VRCSDK3_BASE`); the component does not exist when that SDK is not installed.

![MAEX View Position inspector](/modular-avatar-extensions/view-position.png)

The inspector shows an error help box at the top while no avatar descriptor is assigned: *"Add an avatar descriptor to the avatar root."* The component finds the avatar descriptor itself, from the avatar root above this object, whenever it is validated in the editor; there is no descriptor field to fill in. Below it, a **Settings** section contains **Lock**, a per-axis X/Y/Z switch that decides which world-position axes follow the view position (all on by default). An info box at the bottom reads *"This object will follow the view position."*

In the editor, `Update` runs for scene objects in edit mode (not during Play Mode). If an avatar descriptor is found, it computes the avatar descriptor's `ViewPosition` in world space and moves the object's world position to it on the axes whose **Lock** bits are on, writing the transform only when it differs.

The build step is `ViewPositionPass` in the **Generating** phase, enabled only for VRChat Avatar 3.0 builds (`VRChatAvatar30`) and compiled only when the VRChat SDK base package is present. If the avatar has any View Position components but no `VRC_AvatarDescriptor` on the avatar root, it reports the **Avatar Descriptor Not Found** error and stops. Otherwise it computes the descriptor's view position and sets the world position of every View Position component's transform to that point. The per-axis **Lock** only affects the editor preview: the build writes the full world position. The component is removed at PlatformFinish.

## See also

- [Overview](./Overview.md)
- [Installation](./Installation.md)
