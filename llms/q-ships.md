# Ships — 6 free 3D models (Vehicles)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-ships/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-ships.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 171 KB.

## Models

- [Boat](https://models.codelove.in/models/q-ships-boat/) — https://models.codelove.in/library/q-ships/boat.glb · 172 tris · 0.36×0.16×0.67 · 7 KB
- [Boat WSail](https://models.codelove.in/models/q-ships-boat-wsail/) — https://models.codelove.in/library/q-ships/boat-wsail.glb · 1,020 tris · 0.4×0.85×0.99 · 23 KB
- [Cruise Ship](https://models.codelove.in/models/q-ships-cruise-ship/) — https://models.codelove.in/library/q-ships/cruise-ship.glb · 858 tris · 4×6.6×18 · 18 KB
- [Lifeboat](https://models.codelove.in/models/q-ships-lifeboat/) — https://models.codelove.in/library/q-ships/lifeboat.glb · 626 tris · 0.65×0.21×1.11 · 16 KB
- [Sail Ship](https://models.codelove.in/models/q-ships-sail-ship/) — https://models.codelove.in/library/q-ships/sail-ship.glb · 3,938 tris · 1.7×3.85×6.38 · 71 KB
- [Viking Boat](https://models.codelove.in/models/q-ships-viking-boat/) — https://models.codelove.in/library/q-ships/viking-boat.glb · 1,640 tris · 1.57×2.51×4.2 · 36 KB
