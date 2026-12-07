# Pirate Pack — 8 free 3D models (Weapons 5, Props 3)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-pirate/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-pirate.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 125 KB.

## Models

### Weapons (5)

- [Cannon](https://models.codelove.in/models/q-pirate-cannon/) — https://models.codelove.in/library/q-pirate/cannon.glb · 726 tris · 1.44×1.94×5.27 · 22 KB
- [Gun](https://models.codelove.in/models/q-pirate-gun/) — https://models.codelove.in/library/q-pirate/gun.glb · 626 tris · 0.8×1.67×4.78 · 18 KB
- [Pirate Sword](https://models.codelove.in/models/q-pirate-pirate-sword/) — https://models.codelove.in/library/q-pirate/pirate-sword.glb · 490 tris · 0.64×2.77×0.26 · 13 KB
- [Pistol](https://models.codelove.in/models/q-pirate-pistol/) — https://models.codelove.in/library/q-pirate/pistol.glb · 602 tris · 0.72×1.38×3.91 · 18 KB
- [Rifle](https://models.codelove.in/models/q-pirate-rifle/) — https://models.codelove.in/library/q-pirate/rifle.glb · 856 tris · 0.87×1.63×9.15 · 22 KB

### Props (3)

- [Brass Telescope](https://models.codelove.in/models/q-pirate-brass-telescope/) — https://models.codelove.in/library/q-pirate/brass-telescope.glb · 414 tris · 0.37×0.37×3.2 · 11 KB
- [Chest Animated](https://models.codelove.in/models/q-pirate-chest-animated/) — https://models.codelove.in/library/q-pirate/chest-animated.glb · 366 tris · 2.19×2.59×3.01 · 15 KB · rigged · 2 animations inside
- [Skull](https://models.codelove.in/models/q-pirate-skull/) — https://models.codelove.in/library/q-pirate/skull.glb · 97 tris · 1.99×0.99×1.36 · 5 KB
