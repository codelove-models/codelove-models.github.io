# Survival Pack — 53 free 3D models (Weapons 9, Props 44)

> Part of models.codelove.in (https://models.codelove.in/), 8,715 free 3D models. License: CC0 1.0 — public domain — No attribution required.

- Collection page: https://models.codelove.in/models/collection/q-survival/
- Whole collection as one .zip: https://models.codelove.in/packs/ (file list: https://models.codelove.in/data/packs/q-survival.json)
- Every collection: https://models.codelove.in/llms.txt

- Format: glTF 2.0 binary (.glb), one file per model with textures embedded, compressed with EXT_meshopt_compression and EXT_texture_webp. three.js (GLTFLoader + MeshoptDecoder; drei's useGLTF sets this up) and Babylon.js load them directly; other engines need meshopt support or a decompressed copy.
- Size is the bounding box (width × height × depth) in glTF units, which are metres by the glTF spec; models are Y-up. A few imported models are not to real-world scale, so scale them to fit.
- Rigged humans use a Biped skeleton (root bone Bip01; the child characters use Bip02). The 20 animation clips (10 motions: idle, look around, talk, thoughtful, wave, cheer, clap, dance, walk, run) are separate skeleton-only .glb files in a female (f_) and a male (m_) set: load a character and a clip from its set, then play the clip with THREE.AnimationMixer — the bone names match.
- Each .glb carries its license and credit in the glTF asset block (asset.copyright, asset.extras).

Each line: name and model page — .glb URL · triangles · size · file size, then notes. Total 732 KB.

## Models

### Weapons (9)

- [Axe](https://models.codelove.in/models/q-survival-axe/) — https://models.codelove.in/library/q-survival/axe.glb · 236 tris · 1.26×3.26×0.19 · 9 KB
- [Axe Small](https://models.codelove.in/models/q-survival-axe-small/) — https://models.codelove.in/library/q-survival/axe-small.glb · 176 tris · 0.9×2.46×0.14 · 8 KB
- [Flare Gun](https://models.codelove.in/models/q-survival-flare-gun/) — https://models.codelove.in/library/q-survival/flare-gun.glb · 540 tris · 2.5×1.66×0.6 · 12 KB
- [Pistol 1](https://models.codelove.in/models/q-survival-pistol-1/) — https://models.codelove.in/library/q-survival/pistol-1.glb · 1,040 tris · 1.82×1.16×0.32 · 24 KB
- [Pistol 2](https://models.codelove.in/models/q-survival-pistol-2/) — https://models.codelove.in/library/q-survival/pistol-2.glb · 1,200 tris · 1.82×1.16×0.32 · 25 KB
- [Shotgun 1](https://models.codelove.in/models/q-survival-shotgun-1/) — https://models.codelove.in/library/q-survival/shotgun-1.glb · 1,270 tris · 5.21×0.94×0.25 · 24 KB
- [Shotgun 2](https://models.codelove.in/models/q-survival-shotgun-2/) — https://models.codelove.in/library/q-survival/shotgun-2.glb · 978 tris · 5.79×0.94×0.25 · 19 KB
- [Shotgun Sawed Off](https://models.codelove.in/models/q-survival-shotgun-sawed-off/) — https://models.codelove.in/library/q-survival/shotgun-sawed-off.glb · 956 tris · 3.69×1.02×0.42 · 22 KB
- [Shotgun Short Stock](https://models.codelove.in/models/q-survival-shotgun-short-stock/) — https://models.codelove.in/library/q-survival/shotgun-short-stock.glb · 1,612 tris · 4.47×0.97×0.25 · 26 KB

### Props (44)

- [Backpack](https://models.codelove.in/models/q-survival-backpack/) — https://models.codelove.in/library/q-survival/backpack.glb · 1,748 tris · 3.34×3.12×1.75 · 37 KB
- [Bandages](https://models.codelove.in/models/q-survival-bandages/) — https://models.codelove.in/library/q-survival/bandages.glb · 156 tris · 0.3×0.36×0.32 · 6 KB
- [Battery Big](https://models.codelove.in/models/q-survival-battery-big/) — https://models.codelove.in/library/q-survival/battery-big.glb · 100 tris · 0.3×0.46×0.3 · 7 KB
- [Battery Small](https://models.codelove.in/models/q-survival-battery-small/) — https://models.codelove.in/library/q-survival/battery-small.glb · 132 tris · 0.18×0.46×0.18 · 7 KB
- [Bear Trap Closed](https://models.codelove.in/models/q-survival-bear-trap-closed/) — https://models.codelove.in/library/q-survival/bear-trap-closed.glb · 608 tris · 2.82×1.7×3.54 · 14 KB
- [Bear Trap Open](https://models.codelove.in/models/q-survival-bear-trap-open/) — https://models.codelove.in/library/q-survival/bear-trap-open.glb · 608 tris · 2.99×0.68×3.54 · 13 KB
- [Bonfire](https://models.codelove.in/models/q-survival-bonfire/) — https://models.codelove.in/library/q-survival/bonfire.glb · 616 tris · 2.18×0.68×1.98 · 15 KB
- [Bonfire Fire](https://models.codelove.in/models/q-survival-bonfire-fire/) — https://models.codelove.in/library/q-survival/bonfire-fire.glb · 704 tris · 2.18×2.31×1.98 · 19 KB
- [Can Broken](https://models.codelove.in/models/q-survival-can-broken/) — https://models.codelove.in/library/q-survival/can-broken.glb · 428 tris · 0.47×0.64×0.47 · 11 KB
- [Can Closed](https://models.codelove.in/models/q-survival-can-closed/) — https://models.codelove.in/library/q-survival/can-closed.glb · 428 tris · 0.47×0.64×0.47 · 11 KB
- [Can Open](https://models.codelove.in/models/q-survival-can-open/) — https://models.codelove.in/library/q-survival/can-open.glb · 452 tris · 0.47×0.64×0.47 · 11 KB
- [Can Red](https://models.codelove.in/models/q-survival-can-red/) — https://models.codelove.in/library/q-survival/can-red.glb · 332 tris · 0.47×0.64×0.47 · 10 KB
- [Compass Closed](https://models.codelove.in/models/q-survival-compass-closed/) — https://models.codelove.in/library/q-survival/compass-closed.glb · 484 tris · 0.64×0.81×0.28 · 12 KB
- [Compass Open](https://models.codelove.in/models/q-survival-compass-open/) — https://models.codelove.in/library/q-survival/compass-open.glb · 656 tris · 0.91×0.81×0.7 · 18 KB
- [First Aid Kit](https://models.codelove.in/models/q-survival-first-aid-kit/) — https://models.codelove.in/library/q-survival/first-aid-kit.glb · 754 tris · 1.56×1.36×0.73 · 18 KB
- [First Aid Kit Hard](https://models.codelove.in/models/q-survival-first-aid-kit-hard/) — https://models.codelove.in/library/q-survival/first-aid-kit-hard.glb · 268 tris · 1.88×1.28×0.68 · 10 KB
- [Gas Can](https://models.codelove.in/models/q-survival-gas-can/) — https://models.codelove.in/library/q-survival/gas-can.glb · 788 tris · 1.88×2.47×0.61 · 18 KB
- [Knife](https://models.codelove.in/models/q-survival-knife/) — https://models.codelove.in/library/q-survival/knife.glb · 450 tris · 0.27×1.56×0.08 · 13 KB
- [Match](https://models.codelove.in/models/q-survival-match/) — https://models.codelove.in/library/q-survival/match.glb · 28 tris · 0.04×0.6×0.04 · 4 KB
- [Match Burnt](https://models.codelove.in/models/q-survival-match-burnt/) — https://models.codelove.in/library/q-survival/match-burnt.glb · 76 tris · 0.06×0.57×0.08 · 4 KB
- [Match Fire](https://models.codelove.in/models/q-survival-match-fire/) — https://models.codelove.in/library/q-survival/match-fire.glb · 80 tris · 0.07×0.69×0.07 · 6 KB
- [Matchbox](https://models.codelove.in/models/q-survival-matchbox/) — https://models.codelove.in/library/q-survival/matchbox.glb · 396 tris · 0.54×1.09×0.17 · 12 KB
- [Pan](https://models.codelove.in/models/q-survival-pan/) — https://models.codelove.in/library/q-survival/pan.glb · 246 tris · 1.72×0.34×2.83 · 9 KB
- [Pan Small](https://models.codelove.in/models/q-survival-pan-small/) — https://models.codelove.in/library/q-survival/pan-small.glb · 246 tris · 1.18×0.23×2.19 · 9 KB
- [Phone](https://models.codelove.in/models/q-survival-phone/) — https://models.codelove.in/library/q-survival/phone.glb · 224 tris · 0.42×0.91×0.06 · 8 KB
- [Pot](https://models.codelove.in/models/q-survival-pot/) — https://models.codelove.in/library/q-survival/pot.glb · 326 tris · 1.72×1.04×2.03 · 9 KB
- [Pot Small](https://models.codelove.in/models/q-survival-pot-small/) — https://models.codelove.in/library/q-survival/pot-small.glb · 326 tris · 1.19×0.42×1.41 · 9 KB
- [Propane Tank](https://models.codelove.in/models/q-survival-propane-tank/) — https://models.codelove.in/library/q-survival/propane-tank.glb · 516 tris · 2.15×2.89×2.05 · 14 KB
- [Radio](https://models.codelove.in/models/q-survival-radio/) — https://models.codelove.in/library/q-survival/radio.glb · 481 tris · 1.69×2.1×0.57 · 13 KB
- [Raft](https://models.codelove.in/models/q-survival-raft/) — https://models.codelove.in/library/q-survival/raft.glb · 1,036 tris · 12×4.3×23.6 · 21 KB
- [Raft Paddle](https://models.codelove.in/models/q-survival-raft-paddle/) — https://models.codelove.in/library/q-survival/raft-paddle.glb · 264 tris · 1.67×0.3×14.9 · 8 KB
- [Revolver 1](https://models.codelove.in/models/q-survival-revolver-1/) — https://models.codelove.in/library/q-survival/revolver-1.glb · 1,046 tris · 1.98×0.89×0.29 · 20 KB
- [Revolver 2](https://models.codelove.in/models/q-survival-revolver-2/) — https://models.codelove.in/library/q-survival/revolver-2.glb · 966 tris · 1.47×0.92×0.29 · 19 KB
- [Revolver 3](https://models.codelove.in/models/q-survival-revolver-3/) — https://models.codelove.in/library/q-survival/revolver-3.glb · 1,334 tris · 1.9×0.96×0.29 · 25 KB
- [Shovel](https://models.codelove.in/models/q-survival-shovel/) — https://models.codelove.in/library/q-survival/shovel.glb · 322 tris · 0.81×3.87×0.18 · 12 KB
- [Tent](https://models.codelove.in/models/q-survival-tent/) — https://models.codelove.in/library/q-survival/tent.glb · 784 tris · 14.6×10.3×24.9 · 18 KB
- [Torch](https://models.codelove.in/models/q-survival-torch/) — https://models.codelove.in/library/q-survival/torch.glb · 610 tris · 0.68×2.51×0.67 · 16 KB
- [Trashcan](https://models.codelove.in/models/q-survival-trashcan/) — https://models.codelove.in/library/q-survival/trashcan.glb · 739 tris · 3.72×6.75×4.86 · 16 KB
- [Water Bottle 1](https://models.codelove.in/models/q-survival-water-bottle-1/) — https://models.codelove.in/library/q-survival/water-bottle-1.glb · 168 tris · 0.55×1.85×0.55 · 6 KB
- [Water Bottle 2](https://models.codelove.in/models/q-survival-water-bottle-2/) — https://models.codelove.in/library/q-survival/water-bottle-2.glb · 456 tris · 0.55×1.85×0.55 · 11 KB
- [Water Bottle 3](https://models.codelove.in/models/q-survival-water-bottle-3/) — https://models.codelove.in/library/q-survival/water-bottle-3.glb · 288 tris · 0.5×1.44×0.5 · 10 KB
- [Wood Log](https://models.codelove.in/models/q-survival-wood-log/) — https://models.codelove.in/library/q-survival/wood-log.glb · 202 tris · 3.77×1.09×1.11 · 8 KB
- [Wooden Torch](https://models.codelove.in/models/q-survival-wooden-torch/) — https://models.codelove.in/library/q-survival/wooden-torch.glb · 448 tris · 0.46×2.69×0.42 · 13 KB
- [Wooden Torch Fire](https://models.codelove.in/models/q-survival-wooden-torch-fire/) — https://models.codelove.in/library/q-survival/wooden-torch-fire.glb · 454 tris · 0.62×3.55×0.5 · 15 KB
