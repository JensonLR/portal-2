# RIFTWAR — The Fractured Realms

A free, browser-first 3D fantasy warfare game prototype. This is the main 3D direction for RIFTWAR.

## Play

**Live browser build:** https://riftwar-3d.onrender.com\n\nThe 3D build is hosted separately from the earlier 2D proof of concept on Render.

## Current playable slice

- Third-person 3D battlefield with a stylised dark-fantasy visual direction
- Arcanum battle-mage player character and opposing Hollow Court
- Procedural 3D environment, ruined keeps, causeway, trees, rocks and three rune anchors
- Three-point capture and Sanctum siege win condition
- Allied and enemy vanguard AI with ranged combat
- Arc-bolt casting, rift pulse, blink and Aegis ward
- Two linked, view-rendered rift gates with traversal
- Desktop keyboard/mouse and mobile touch controls
- No external proprietary Portal assets are bundled in this browser build

## Controls

**Desktop:** WASD to move, mouse to look, left-click to cast, Q for rift pulse, Space to blink and Shift to raise a ward. E gives contextual feedback near the rifts.

**Mobile:** virtual joystick to move, drag the right side to look and use the four action buttons.

## Run locally

Open `riftwar-3d/index.html` through a local static web server. The page imports Three.js from jsDelivr, so an internet connection is required. No bundler or build step is currently required.

## Project layout

- `riftwar-3d/index.html` — self-contained 3D browser game slice.
- `docs/RIFTWAR-3D-DESIGN.md` — design direction, systems and roadmap.
- `docs/SOURCE-REPOSITORY-AUDIT.md` — what the Portal 2 archive contains and the reuse/licensing boundary.\n- `CREDITS-RIFTWAR.md` — third-party credits and asset provenance ledger.

The earlier 2D proof of concept remains under `riftwar-web/` for comparison. The 3D build is the active direction.

## Source and asset provenance

The parent repository contains an archival Portal 2 / Source development tree with Valve-copyrighted source headers, but no root SDK licence file. Its README describes it as an archive. It is not the same thing as Valve's currently published Source SDK 2013 repository.

Valve's published Source SDK 2013 licence is limited to free, non-commercial modified Valve games running on Source 1 and includes specific redistribution conditions. Valve's Steamworks mod guidance also says mods should be based on an official SDK and excludes leaked or stolen source. We have not established that the archived Portal 2 source in this repository is an authorised SDK distribution for reuse in a separate browser game. Therefore the 3D browser implementation does not copy Valve C++ source or bundle Portal 2 game assets. The archive has been inspected as a technical reference for paired portal placement, transformed portal views and traversal concepts. The browser implementation is original Three.js code.

The repository scan found no Portal 2 model, BSP map, VTF/VMT material or VPK game-content files. It contains Portal-related UI/achievement images and one unrelated WAV file, not a usable 3D asset library. The 3D scene currently uses original procedural geometry and materials.

Before using Portal 2 game files in a distributable build, verify the exact Valve terms and use an approved mod workflow. Credits do not replace permission. This project is free and non-commercial.

## Current status

This is an early 3D vertical slice, not a finished game. It proves a third-person battlefield, basic squad combat, objective capture, siege pressure and a first view-through rift implementation. It still needs substantial iteration: better combat feel, class identities, richer AI, animation, audio, environment art, accessibility, performance profiling and playtesting.
