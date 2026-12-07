# Cute Monsters — 21 free 3D models (Characters 20, Ghosts 1)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-cute-monsters/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-cute-monsters.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 1.3 MB.

## Models

### Characters (20)

- [Alien](https://models.codelove.in/models/q-cute-monsters-alien/) — https://models.codelove.in/library/q-cute-monsters/alien.glb · 1,720 tris · 2.19×2.06×1.42 · 74 KB · rigged · 10 animations inside
- [Alien Tall](https://models.codelove.in/models/q-cute-monsters-alien-tall/) — https://models.codelove.in/library/q-cute-monsters/alien-tall.glb · 1,592 tris · 2.03×2.11×1.57 · 63 KB · rigged · 10 animations inside
- [Bat](https://models.codelove.in/models/q-cute-monsters-bat/) — https://models.codelove.in/library/q-cute-monsters/bat.glb · 1,200 tris · 3.21×1.75×1.42 · 54 KB · rigged · 3 animations inside
- [Bee](https://models.codelove.in/models/q-cute-monsters-bee/) — https://models.codelove.in/library/q-cute-monsters/bee.glb · 1,492 tris · 2.89×1.9×1.49 · 60 KB · rigged · 3 animations inside
- [Cactus](https://models.codelove.in/models/q-cute-monsters-cactus/) — https://models.codelove.in/library/q-cute-monsters/cactus.glb · 1,500 tris · 2.37×2.22×1.46 · 74 KB · rigged · 10 animations inside
- [Chicken](https://models.codelove.in/models/q-cute-monsters-chicken/) — https://models.codelove.in/library/q-cute-monsters/chicken.glb · 1,040 tris · 2.27×1.61×1.55 · 38 KB · rigged · 1 animation inside
- [Crab](https://models.codelove.in/models/q-cute-monsters-crab/) — https://models.codelove.in/library/q-cute-monsters/crab.glb · 1,820 tris · 2.57×1.57×1.42 · 77 KB · rigged · 10 animations inside
- [Cthulhu](https://models.codelove.in/models/q-cute-monsters-cthulhu/) — https://models.codelove.in/library/q-cute-monsters/cthulhu.glb · 1,576 tris · 3.21×1.56×1.49 · 52 KB · rigged · 2 animations inside
- [Cyclops](https://models.codelove.in/models/q-cute-monsters-cyclops/) — https://models.codelove.in/library/q-cute-monsters/cyclops.glb · 972 tris · 1.64×1.67×1.47 · 66 KB · rigged · 10 animations inside
- [Deer](https://models.codelove.in/models/q-cute-monsters-deer/) — https://models.codelove.in/library/q-cute-monsters/deer.glb · 1,180 tris · 1.89×1.9×1.45 · 61 KB · rigged · 10 animations inside
- [Demon](https://models.codelove.in/models/q-cute-monsters-demon/) — https://models.codelove.in/library/q-cute-monsters/demon.glb · 1,640 tris · 1.98×1.62×1.42 · 79 KB · rigged · 10 animations inside
- [Green Demon](https://models.codelove.in/models/q-cute-monsters-green-demon/) — https://models.codelove.in/library/q-cute-monsters/green-demon.glb · 1,280 tris · 1.68×1.62×1.42 · 72 KB · rigged · 10 animations inside
- [Mushroom](https://models.codelove.in/models/q-cute-monsters-mushroom/) — https://models.codelove.in/library/q-cute-monsters/mushroom.glb · 868 tris · 1.92×2.07×1.93 · 39 KB · rigged · 1 animation inside
- [Panda](https://models.codelove.in/models/q-cute-monsters-panda/) — https://models.codelove.in/library/q-cute-monsters/panda.glb · 1,428 tris · 1.83×1.64×1.47 · 78 KB · rigged · 10 animations inside
- [Penguin](https://models.codelove.in/models/q-cute-monsters-penguin/) — https://models.codelove.in/library/q-cute-monsters/penguin.glb · 1,040 tris · 2.27×1.61×1.55 · 37 KB · rigged · 1 animation inside
- [Pig](https://models.codelove.in/models/q-cute-monsters-pig/) — https://models.codelove.in/library/q-cute-monsters/pig.glb · 1,316 tris · 1.9×1.64×1.89 · 42 KB · rigged · 1 animation inside
- [Skull](https://models.codelove.in/models/q-cute-monsters-skull/) — https://models.codelove.in/library/q-cute-monsters/skull.glb · 450 tris · 1.46×1.55×1.47 · 50 KB · rigged · 10 animations inside
- [Tree](https://models.codelove.in/models/q-cute-monsters-tree/) — https://models.codelove.in/library/q-cute-monsters/tree.glb · 1,368 tris · 2.81×2.85×1.73 · 77 KB · rigged · 10 animations inside
- [Yellow Dragon](https://models.codelove.in/models/q-cute-monsters-yellow-dragon/) — https://models.codelove.in/library/q-cute-monsters/yellow-dragon.glb · 1,592 tris · 3.21×1.65×1.42 · 82 KB · rigged · 8 animations inside
- [Yeti](https://models.codelove.in/models/q-cute-monsters-yeti/) — https://models.codelove.in/library/q-cute-monsters/yeti.glb · 1,292 tris · 1.68×1.67×1.44 · 70 KB · rigged · 10 animations inside

### Ghosts (1)

- [Ghost](https://models.codelove.in/models/q-cute-monsters-ghost/) — https://models.codelove.in/library/q-cute-monsters/ghost.glb · 1,000 tris · 1.45×1.4×1.46 · 69 KB · rigged · 10 animations inside
