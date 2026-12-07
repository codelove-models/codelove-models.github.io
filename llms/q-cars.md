# Low Poly Cars — 6 free 3D models (Vehicles)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-cars/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-cars.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 165 KB.

## Models

- [Basic Car](https://models.codelove.in/models/q-cars-basic-car/) — https://models.codelove.in/library/q-cars/basic-car.glb · 1,868 tris · 2.01×1.58×4.2 · 30 KB
- [Cop Car](https://models.codelove.in/models/q-cars-cop-car/) — https://models.codelove.in/library/q-cars/cop-car.glb · 1,740 tris · 1.86×1.76×3.99 · 29 KB
- [Race Car](https://models.codelove.in/models/q-cars-race-car/) — https://models.codelove.in/library/q-cars/race-car.glb · 1,871 tris · 2.63×1.45×4.92 · 31 KB
- [Simple Car High](https://models.codelove.in/models/q-cars-simple-car-high/) — https://models.codelove.in/library/q-cars/simple-car-high.glb · 1,503 tris · 2.14×1.6×4.03 · 24 KB
- [Simple Car Short](https://models.codelove.in/models/q-cars-simple-car-short/) — https://models.codelove.in/library/q-cars/simple-car-short.glb · 1,502 tris · 2.19×1.57×4.03 · 24 KB
- [Taxi](https://models.codelove.in/models/q-cars-taxi/) — https://models.codelove.in/library/q-cars/taxi.glb · 1,590 tris · 1.84×1.69×3.97 · 27 KB
