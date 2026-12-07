# Animated Fish — 7 free 3D models (Animals)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-fish/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-fish.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 202 KB.

## Models

- [Dolphin](https://models.codelove.in/models/q-fish-dolphin/) — https://models.codelove.in/library/q-fish/dolphin.glb · 440 tris · 3.29×2.99×9.27 · 25 KB · rigged · 1 animation inside
- [Fish1](https://models.codelove.in/models/q-fish-fish1/) — https://models.codelove.in/library/q-fish/fish1.glb · 544 tris · 1.15×2.67×7.98 · 26 KB · rigged · 1 animation inside
- [Fish2](https://models.codelove.in/models/q-fish-fish2/) — https://models.codelove.in/library/q-fish/fish2.glb · 502 tris · 1.29×6.15×9.87 · 25 KB · rigged · 1 animation inside
- [Fish3](https://models.codelove.in/models/q-fish-fish3/) — https://models.codelove.in/library/q-fish/fish3.glb · 686 tris · 0.96×4.06×7.88 · 29 KB · rigged · 1 animation inside
- [Manta Ray](https://models.codelove.in/models/q-fish-manta-ray/) — https://models.codelove.in/library/q-fish/manta-ray.glb · 696 tris · 8.39×1.34×11.7 · 40 KB · rigged · 1 animation inside
- [Shark](https://models.codelove.in/models/q-fish-shark/) — https://models.codelove.in/library/q-fish/shark.glb · 644 tris · 5.83×5.18×15.8 · 27 KB · rigged · 1 animation inside
- [Whale](https://models.codelove.in/models/q-fish-whale/) — https://models.codelove.in/library/q-fish/whale.glb · 447 tris · 4.06×3.19×10.2 · 29 KB · rigged · 1 animation inside
