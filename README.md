# Tavern Guild assets

Runtime files loaded by the **Tavern Guild** stream widget (AkhiStreamStudio).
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

Format: glTF binary with `EXT_meshopt_compression`, `KHR_mesh_quantization` and `EXT_texture_webp`; skinned, 4 bone influences per vertex.

Files in a released version tag never change. New or fixed files ship under a new tag.

## Terms

Copyright (c) 2026 AkhiStreamStudio. All rights reserved.
These files are provided only for use by the Tavern Guild widget. Do not redistribute, resell or reuse them in other products.
The 3D models were created with AI-assisted tools.
