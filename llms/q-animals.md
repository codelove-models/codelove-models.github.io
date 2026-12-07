# Low Poly Animals — 5 free 3D models (Animals)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-animals/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-animals.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 134 KB.

## Models

- [Bird](https://models.codelove.in/models/q-animals-bird/) — https://models.codelove.in/library/q-animals/bird.glb · 158 tris · 3.21×2.61×6.11 · 19 KB · rigged · 3 animations inside
- [Chick](https://models.codelove.in/models/q-animals-chick/) — https://models.codelove.in/library/q-animals/chick.glb · 250 tris · 4.24×4.77×2.67 · 26 KB · rigged · 1 animation inside
- [Fish](https://models.codelove.in/models/q-animals-fish/) — https://models.codelove.in/library/q-animals/fish.glb · 304 tris · 1.88×2.03×5.42 · 20 KB · rigged · 1 animation inside
- [Red Fox](https://models.codelove.in/models/q-animals-red-fox/) — https://models.codelove.in/library/q-animals/red-fox.glb · 490 tris · 1.55×2.31×5.26 · 33 KB · rigged · 1 animation inside
- [Whale](https://models.codelove.in/models/q-animals-whale/) — https://models.codelove.in/library/q-animals/whale.glb · 954 tris · 3.3×2.94×9.3 · 36 KB · rigged · 2 animations inside
