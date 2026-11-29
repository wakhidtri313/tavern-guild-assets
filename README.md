# Tavern Guild assets

Runtime files loaded by AkhiStreamStudio stream widgets: **Tavern Guild** (`chars/`) and **Christmas Market Starting Soon** (`christmas/`).
The widget fetches these files through jsDelivr at a pinned version, for example:

```
https://cdn.jsdelivr.net/gh/wakhidtri313/tavern-guild-assets@v1.1.0/chars/a1_knight.glb
```

| File | Character | Clips |
|---|---|---|
| `chars/a1_knight.glb` | Knight | walk, sit, sit (foot shake), happy idle, idle |
| `chars/a2_mage.glb` | Mage | same 5 clips |
| `chars/a3_ranger.glb` | Ranger | same 5 clips |
| `chars/a4_bard.glb` | Bard | same 5 clips |
| `chars/a5_rogue.glb` | Rogue | same 5 clips |
| `chars/a6_keeper.glb` | Tavern keeper (male) | happy idle, idle |
| `chars/a7_keeper_f.glb` | Tavern keeper (female, added in v1.1.0) | walk, happy idle, idle |

## Christmas Market Starting Soon (`christmas/`)

The widget pins the commit that added this folder (a commit hash never changes, like a release tag):

```
https://cdn.jsdelivr.net/gh/wakhidtri313/tavern-guild-assets@<commit>/christmas/x1_elf.glb
```

| File | Character | Clips |
|---|---|---|
| `christmas/x1_elf.glb` | Elf | idle, walk, happy idle, wrist tap, pointing, gesture idle, maraschino dance, hip hop dance, joyful jump, salute |
| `christmas/x2_dwarf.glb` | Dwarf | same 10 clips |
| `christmas/x3_santa.glb` | Santa | same 10 clips |

Format (all files): glTF binary with `EXT_meshopt_compression`, `KHR_mesh_quantization` and `EXT_texture_webp`; skinned, 4 bone influences per vertex.

Files in a released version tag or a pinned commit never change. New or fixed files ship as new files under a new tag or commit.

## Terms

Copyright (c) 2026 AkhiStreamStudio. All rights reserved.
These files are provided only for use by the AkhiStreamStudio widgets named above. Do not redistribute, resell or reuse them in other products.
The 3D models were created with AI-assisted tools.
