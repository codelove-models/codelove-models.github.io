# Animated Animals — 5 free 3D models (Animals)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-animals-2/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-animals-2.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 718 KB.

## Models

- [Cat](https://models.codelove.in/models/q-animals-2-cat/) — https://models.codelove.in/library/q-animals-2/cat.glb · 807 tris · 5.67×4.43×1.42 · 62 KB · rigged · 2 animations inside
- [Dog](https://models.codelove.in/models/q-animals-2-dog/) — https://models.codelove.in/library/q-animals-2/dog.glb · 602 tris · 6.91×4.38×2.13 · 55 KB · rigged · 2 animations inside
- [Eagle](https://models.codelove.in/models/q-animals-2-eagle/) — https://models.codelove.in/library/q-animals-2/eagle.glb · 24,800 tris · 12.5×1.48×5.14 · 500 KB · rigged · 2 animations inside
- [Piranha](https://models.codelove.in/models/q-animals-2-piranha/) — https://models.codelove.in/library/q-animals-2/piranha.glb · 1,388 tris · 2.44×5.05×8.94 · 48 KB · rigged · 2 animations inside
- [Wolf](https://models.codelove.in/models/q-animals-2-wolf/) — https://models.codelove.in/library/q-animals-2/wolf.glb · 622 tris · 9.98×5.3×2.21 · 54 KB · rigged · 2 animations inside
