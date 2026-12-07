# Public Transport — 12 free 3D models (Vehicles 10, Bikes 2)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-public-transport/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-public-transport.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 261 KB.

## Models

### Vehicles (10)

- [Ambulance](https://models.codelove.in/models/q-public-transport-ambulance/) — https://models.codelove.in/library/q-public-transport/ambulance.glb · 1,643 tris · 2.84×2.91×5.72 · 33 KB
- [Bus](https://models.codelove.in/models/q-public-transport-bus/) — https://models.codelove.in/library/q-public-transport/bus.glb · 1,530 tris · 4.09×1.68×1.75 · 29 KB
- [School Bus](https://models.codelove.in/models/q-public-transport-school-bus/) — https://models.codelove.in/library/q-public-transport/school-bus.glb · 1,782 tris · 4.61×2.19×1.88 · 31 KB
- [Taxi](https://models.codelove.in/models/q-public-transport-taxi/) — https://models.codelove.in/library/q-public-transport/taxi.glb · 1,606 tris · 1.84×1.45×3.79 · 26 KB
- [Traffic Cone](https://models.codelove.in/models/q-public-transport-traffic-cone/) — https://models.codelove.in/library/q-public-transport/traffic-cone.glb · 136 tris · 1×1.26×1 · 6 KB
- [Traffic Light](https://models.codelove.in/models/q-public-transport-traffic-light/) — https://models.codelove.in/library/q-public-transport/traffic-light.glb · 842 tris · 0.21×1.87×0.14 · 18 KB
- [Traffic Sign1](https://models.codelove.in/models/q-public-transport-traffic-sign1/) — https://models.codelove.in/library/q-public-transport/traffic-sign1.glb · 104 tris · 0.11×1.51×0.47 · 5 KB
- [Traffic Sign2](https://models.codelove.in/models/q-public-transport-traffic-sign2/) — https://models.codelove.in/library/q-public-transport/traffic-sign2.glb · 84 tris · 0.46×1.49×0.13 · 6 KB
- [Traffic Sign3](https://models.codelove.in/models/q-public-transport-traffic-sign3/) — https://models.codelove.in/library/q-public-transport/traffic-sign3.glb · 100 tris · 0.44×1.42×0.11 · 6 KB
- [Train](https://models.codelove.in/models/q-public-transport-train/) — https://models.codelove.in/library/q-public-transport/train.glb · 712 tris · 2.13×2.2×7.02 · 15 KB

### Bikes (2)

- [Bicycle](https://models.codelove.in/models/q-public-transport-bicycle/) — https://models.codelove.in/library/q-public-transport/bicycle.glb · 2,968 tris · 1.49×3.15×5.83 · 57 KB
- [Square Frame Bicycle](https://models.codelove.in/models/q-public-transport-square-frame-bicycle/) — https://models.codelove.in/library/q-public-transport/square-frame-bicycle.glb · 1,304 tris · 1.5×3.15×5.83 · 29 KB
