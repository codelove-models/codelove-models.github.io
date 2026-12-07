# Animated Knight — 9 free 3D models (Characters 1, Weapons 3, Props 5)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-knight/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-knight.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 256 KB.

## Models

### Characters (1)

- [Knight Character](https://models.codelove.in/models/q-knight-knight-character/) — https://models.codelove.in/library/q-knight/knight-character.glb · 956 tris · 6.8×5.6×1.38 · 145 KB · rigged · 12 animations inside

### Weapons (3)

- [Katana](https://models.codelove.in/models/q-knight-katana/) — https://models.codelove.in/library/q-knight/katana.glb · 504 tris · 0.32×3.77×0.59 · 13 KB
- [Short Sword](https://models.codelove.in/models/q-knight-short-sword/) — https://models.codelove.in/library/q-knight/short-sword.glb · 510 tris · 0.8×3.45×0.22 · 14 KB
- [Sword](https://models.codelove.in/models/q-knight-sword/) — https://models.codelove.in/library/q-knight/sword.glb · 524 tris · 0.77×4.35×0.23 · 14 KB

### Props (5)

- [Club](https://models.codelove.in/models/q-knight-club/) — https://models.codelove.in/library/q-knight/club.glb · 460 tris · 0.82×2.83×0.81 · 12 KB
- [Helmet1](https://models.codelove.in/models/q-knight-helmet1/) — https://models.codelove.in/library/q-knight/helmet1.glb · 568 tris · 1.59×1.68×1.58 · 16 KB
- [Helmet2](https://models.codelove.in/models/q-knight-helmet2/) — https://models.codelove.in/library/q-knight/helmet2.glb · 772 tris · 1.49×2.05×1.61 · 17 KB
- [Helmet3](https://models.codelove.in/models/q-knight-helmet3/) — https://models.codelove.in/library/q-knight/helmet3.glb · 656 tris · 1.34×1.97×1.53 · 20 KB
- [Shoulder Pads](https://models.codelove.in/models/q-knight-shoulder-pads/) — https://models.codelove.in/library/q-knight/shoulder-pads.glb · 96 tris · 2.61×0.46×1.03 · 4 KB
