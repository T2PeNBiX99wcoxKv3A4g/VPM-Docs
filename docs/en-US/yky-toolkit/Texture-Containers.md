# Texture Containers

Two ScriptedImporter assets generate a `Texture2D` main object so the asset can be assigned directly to Material texture slots:

- **Texture Container** (`.ykytexcontainer`) merges a stack of layers into one texture.
- **Mask Texture Container** (`.ykymaskcontainer`) packs up to four mask textures into the R, G, B and A channels.

Create either from **Assets &gt; Create &gt; YKYToolkit &gt; Texture Container** or **Mask Texture Container**. Edits are kept in a draft and only saved and reimported when **Apply** is pressed.

## Texture Container Inspector

The layer list holds source `Texture2D` assets in compositing order. The first enabled layer decides the output size; later layers are composited on top.

- Drag `Texture2D` assets onto the list (or use `+`) to add layers; drag onto a layer's texture field to replace that layer's texture.
- Drag the handle to reorder layers; use the footer buttons to add, remove or clear all layers.
- Right-click a layer for **Move Up**, **Move Down**, **Duplicate** and **Delete**.
- Each layer has enabled, texture, tint, **Use Alpha**, opacity, blend mode (Normal, Multiply, Add, Screen, Overlay, Darken, Lighten, Difference, Subtract), HSV/Gamma and per-layer reset.

![Texture Container Inspector](/yky-toolkit/texture-container-inspector.png)

### Texture options

The **Texture Options** card covers the supported TextureImporter-style settings:

- **Texture Type**, **Texture Shape**, **sRGB**, **Alpha Source** and **Alpha Is Transparency**.
- **Advanced**: Non-Power of 2, Read/Write, Virtual Texture Only, Generate Mipmaps, Use Mipmap Limits, Mipmap Limit Group, Mip Streaming, Priority, Mipmap Filtering (Box/Kaiser), Preserve Coverage/Alpha Cutoff, Replicate Border, Fadeout to Gray, Ignore PNG Gamma, Swizzle, Wrap Mode, Filter Mode and Aniso Level.

![Texture Options and Advanced settings](/yky-toolkit/texture-container-options.png)

### Platform settings

The **Platform Settings** card has **Default**, **Standalone**, **Android** and **iOS** tabs. Platform tabs have an override toggle and can set Max Size, Resize Algorithm, Format and Compressor Quality. Default has the shared Max Size, Resize Algorithm, Format, Compression, Use Crunch Compression and — when applicable — Compressor Quality. Formats include Automatic, DXT1, DXT5, BC7, ASTC 4x4/6x6/8x8, ETC2, RGBA 32 bit and RGB 24 bit. The override of the active build target is applied during import.

![Platform settings](/yky-toolkit/texture-container-platforms.png)

The compression controls switch with the selected Format: Automatic shows the Compression preset and crunch options; explicit compressed formats show Compressor Quality; uncompressed formats hide them all.

### Apply and Revert

Changes never apply automatically. **Apply** saves the JSON and reimports the generated texture; **Revert** reloads the last applied state. Leaving the Inspector with unsaved changes opens a Save/Cancel dialog. Previously generated old root-level JSON option fields are migrated automatically.

## Mask Texture Container Inspector

The mask container packs luminance from four optional source textures into R, G, B and A. Each channel has a `Texture2D` field and an **invert** toggle; empty channels output `0`. **Clear** empties all four channels.

![Mask Texture Container Inspector](/yky-toolkit/texture-mask-inspector.png)

The mask Inspector shares the same Texture Options, Platform Settings, Apply and Revert behaviour as the layer container.
