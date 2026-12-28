# BDCC body visual pass 01

This pass adds a restrained, UV-based form-lighting layer to meshes that use
`MeshInstanceWithPattern` and the advanced skin shader.

## What changes

- Adds soft lateral shading and a centered highlight to the shared skin material.
- Applies after skin patterns, optional overlays, writing decals, and other existing surface layers.
- Leaves alpha handling, skeleton binding, mesh geometry, UV layout, skin palettes,
  and gameplay state untouched.
- Exposes two per-mesh controls in the Inspector:
  - `formShadingStrength` (0.0–0.30, default 0.12)
  - `formHighlightStrength` (0.0–0.12, default 0.045)

The default effect is deliberately subtle. Set either value to zero on a mesh to
disable that part of the effect, or adjust it per body part where the UV silhouette
is unusually asymmetric.

## Scope and compatibility

The enhancement is active only when BDCC's advanced skin shader path is enabled.
The existing non-advanced material path remains unchanged. Because the shader uses
the part's local UVs, this is a visual depth cue rather than a replacement for
sculpted geometry or a new anatomical mesh.

## Manual verification checklist

- Enable advanced shaders and compare a human, canine/feline, and scaled character.
- Check torso, head, breasts, upper/lower arms, hands, upper/lower legs, and feet.
- Verify that colors, custom overlays, body writing, alpha edges, and animation
  deformation remain unchanged.
- Confirm that disabling advanced shaders restores the original material path.
