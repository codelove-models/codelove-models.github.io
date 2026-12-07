# Animated Monsters — 4 free 3D models (Characters 3, Skeletons 1)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-monsters/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-monsters.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 334 KB.

## Models

### Characters (3)

- [Bat](https://models.codelove.in/models/q-monsters-bat/) — https://models.codelove.in/library/q-monsters/bat.glb · 1,046 tris · 2.73×4.08×4.31 · 98 KB · rigged · 5 animations inside
- [Dragon](https://models.codelove.in/models/q-monsters-dragon/) — https://models.codelove.in/library/q-monsters/dragon.glb · 1,344 tris · 3.41×3.85×3.71 · 114 KB · rigged · 5 animations inside
- [Slime](https://models.codelove.in/models/q-monsters-slime/) — https://models.codelove.in/library/q-monsters/slime.glb · 1,440 tris · 2.54×1.95×3.06 · 55 KB · rigged · 4 animations inside

### Skeletons (1)

- [Skeleton](https://models.codelove.in/models/q-monsters-skeleton/) — https://models.codelove.in/library/q-monsters/skeleton.glb · 1,810 tris · 4.61×5.09×1.33 · 67 KB · rigged · 5 animations inside
