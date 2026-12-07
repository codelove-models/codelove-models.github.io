# Animated Mechs — 4 free 3D models (Characters)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-mechs/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-mechs.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 1.9 MB.

## Models

- [George](https://models.codelove.in/models/q-mechs-george/) — https://models.codelove.in/library/q-mechs/george.glb · 7,864 tris · 7.26×6.53×2.46 · 583 KB · rigged · 40 animations inside
- [Leela](https://models.codelove.in/models/q-mechs-leela/) — https://models.codelove.in/library/q-mechs/leela.glb · 2,368 tris · 2.96×5.28×2.67 · 409 KB · rigged · 36 animations inside
- [Mike](https://models.codelove.in/models/q-mechs-mike/) — https://models.codelove.in/library/q-mechs/mike.glb · 6,062 tris · 8.54×5.33×1.66 · 506 KB · rigged · 36 animations inside
- [Stan](https://models.codelove.in/models/q-mechs-stan/) — https://models.codelove.in/library/q-mechs/stan.glb · 6,110 tris · 8.55×6.46×1.57 · 469 KB · rigged · 36 animations inside
