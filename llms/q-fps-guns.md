# Animated FPS Guns — 6 free 3D models (Weapons)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-fps-guns/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-fps-guns.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 248 KB.

## Models

- [Compact SMG](https://models.codelove.in/models/q-fps-guns-p90/) — https://models.codelove.in/library/q-fps-guns/p90.glb · 954 tris · 1.37×3.6×11.1 · 25 KB · rigged · 2 animations inside
- [Pistol](https://models.codelove.in/models/q-fps-guns-pistol/) — https://models.codelove.in/library/q-fps-guns/pistol.glb · 1,491 tris · 9.73×6.3×1.51 · 39 KB · rigged · 3 animations inside
- [Revolver](https://models.codelove.in/models/q-fps-guns-revolver/) — https://models.codelove.in/library/q-fps-guns/revolver.glb · 2,812 tris · 2.86×5.23×9.61 · 59 KB · rigged · 2 animations inside
- [Rifle](https://models.codelove.in/models/q-fps-guns-rifle/) — https://models.codelove.in/library/q-fps-guns/rifle.glb · 1,912 tris · 0.4×1.68×9.6 · 47 KB · rigged · 3 animations inside
- [Shotgun](https://models.codelove.in/models/q-fps-guns-shotgun/) — https://models.codelove.in/library/q-fps-guns/shotgun.glb · 1,033 tris · 0.48×1.69×8.54 · 32 KB · rigged · 3 animations inside
- [Sniper Rifle](https://models.codelove.in/models/q-fps-guns-sniper-rifle/) — https://models.codelove.in/library/q-fps-guns/sniper-rifle.glb · 1,710 tris · 0.49×1.73×9.79 · 46 KB · rigged · 3 animations inside
