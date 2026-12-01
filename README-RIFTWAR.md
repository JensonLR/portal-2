# RIFTWAR: The Fractured Realms

A free, personal browser-game experiment built in a separate folder inside this repository. The first playable slice is a top-down fantasy battlefield: the Arcanum fights the Hollow Court over three Rift Anchors, then pushes to destroy the opposing Sanctum.

## Play

Open the game locally by opening `riftwar-web/index.html` in a modern browser, or serve the folder with any static file server. No build step, package manager, or third-party runtime is required.

- **Desktop:** WASD / arrow keys to move, mouse to aim, left click to cast, right click to place rifts on rune stones, Space to blink and Shift to ward.
- **Touch:** left virtual stick to move; CAST, RIFT, BLINK and WARD buttons on the right.
- Capture all three anchors to expose the enemy Sanctum. The team that loses its Sanctum loses the battle.

## Project structure

- `riftwar-web/index.html` — self-contained playable browser prototype.
- `docs/RIFTWAR-GAME-DESIGN.md` — game direction, rules, systems and development roadmap.

## Relationship to the parent repository

The parent repository is an archival Portal 2 / Source engine development tree. This browser prototype is deliberately isolated in `riftwar-web/` and does not compile, execute, copy or redistribute Valve's Source code or Portal game assets. The Source tree remains useful as a research reference for understanding portal placement, traversal, rendering and gameplay architecture. A browser game is not a Source-engine mod: it is a separate implementation of an original fantasy game concept.

The project is for personal, non-commercial experimentation. Keep any use of Valve code, tools or assets within the applicable Valve/Source SDK terms. Do not publish proprietary game assets or SDK material as standalone downloads.

## Current status

This is an early vertical slice, not a finished game. It currently includes a single-player battlefield, simple allied/enemy AI, three capture points, spell projectiles, health/mana, blink, ward, linked rifts, and a Sanctum win condition. Multiplayer, proper 3D, authored character art, sound, campaign progression, class selection and robust combat balancing are future work.
