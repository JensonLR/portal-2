# Portal 2 repository audit and reuse decision

Audit date: 1 December 2026  
Repository: `JensonLR/portal-2`  
Branch inspected: `main`

## What is in the repository
The recursive Git tree contains 17,508 tracked paths. The root README describes it as an archival Portal 2 / Source engine development tree and reports approximately 2.43 GB uncompressed. It includes:
- Source engine and game C++ headers and implementation.
- Portal / Portal 2 client, server and shared gameplay code.
- Portal rendering code, including `game/client/portal/portalrender.cpp`.
- Portal gun and portal entity code, including `game/client/portal/c_weapon_portalgun.cpp`, `game/server/portal/weapon_portalgun.cpp` and `game/client/portal/c_prop_portal.cpp`.
- VPC project scripts and build/tooling files.
- Portal 2 UI/achievement images and some development-tool bitmaps.

## What is not in the repository
The recursive scan did not find Portal 2 game model files (`.mdl` and related model companions), compiled maps (`.bsp`), game materials (`.vmt` / `.vtf`) or game package archives (`.vpk`). It found one WAV file, located under a GameMonkey language example, which is not a Portal 2 game sound library. The image files are mostly Portal 2 achievement, promo and UI art, not 3D environment/character assets.

Therefore this repository cannot provide the original Portal 2 3D world, characters, weapons or animation assets as a ready-to-use library.

## Licence / provenance checks
- The repository root has a README but no root `LICENSE` file or root third-party legal notices file in the tracked tree.
- Portal source files contain Valve copyright notices.
- The repository README calls the contents an archive. The repository itself does not establish that this particular Portal 2 source snapshot is the official SDK release or that the person uploading it had redistribution rights.
- Valve's published Source SDK 2013 repository has its own `LICENSE`. That licence permits use/modification to develop a modified Valve game running on Source 1, provided it is free and meets Valve's terms. It does not make every Valve source archive or every derivative browser game automatically licensed.
- Valve's Steamworks guidance says Source mods should be based on an official SDK and says use of leaked or stolen source code is not permitted.

## Decision for RIFTWAR
RIFTWAR's agreed target is a browser-playable 3D game. The Source 1 engine is a native game runtime and its SDK licence is specifically for modified Valve games running on Source 1. It is not a way to embed Source engine code in a Three.js browser game.

The 3D browser build therefore:
1. Does not copy Valve C++ files into the new game.
2. Does not bundle Portal 2 game assets or Valve UI artwork.
3. Uses the Portal source as a study reference for the high-level technical problems of paired portals, view transforms and traversal.
4. Implements those mechanics with original Three.js code.
5. Uses original procedural fantasy geometry and materials until original or clearly licensed production assets are introduced.

This is a conservative provenance decision, not a claim that every possible private use is unlawful. If the project changes into a genuine Source mod, the correct next step is to base it on Valve's official Source SDK and the relevant approved base game / mod workflow. If a specific asset is to be reused, record its exact source, rights, attribution requirements and redistribution conditions before adding it to the public build.

## Official references
- Valve, [Source SDK 2013 repository and licence](https://github.com/ValveSoftware/source-sdk-2013)
- Valve, [Steamworks: Distributing Source Engine Games / Mods](https://partner.steamgames.com/doc/sdk/uploading/distributing_source_engine)
- Valve, [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/)

Credits are important and will be included, but attribution is not a substitute for a licence or permission.
