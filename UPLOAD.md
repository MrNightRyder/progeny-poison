# Uploading Progeny Poison to Second Life

Nothing here has been uploaded yet.

## 1. Mesh
Build > Upload > Model, choose `mesh/progeny_poison.dae`.
- Level of Detail tab: High is the main file. Set Medium, Low and Lowest to "Load from file":
  `progeny_poison_LOD2_medium.dae`, `progeny_poison_LOD1_low.dae`, `progeny_poison_LOD0_lowest.dae`
- Physics tab: use Level of Detail, Lowest.
- Calculate weights and fee, read the numbers, then upload.

It rezzes as two linked pieces: the bottle (about 16 x 12 x 27 cm) and the tag. Unlink the tag for a hand-held version.

## 2. Materials
Build > Upload > Material, once for each file in `materials/`. `pp_metal` holds 2048 textures, so check the fee shown before accepting.

## 3. Apply them
Select Face, then drop the PBR material on each. Faces should come in A-Z by material name, but confirm by clicking them:

| Bottle face | Material |
|---|---|
| 0 | pp_glass (transparent) |
| 1 | pp_liquid |
| 2 | pp_metal |
| 3 | pp_props (wax, cork, garnet, twine) |

The tag has one face: `pp_props`.

People on viewers without PBR see the plain texture slot. For them, put the matching `textures/*_base.png` there (`pp_glass_basecolor.png` for the glass).
