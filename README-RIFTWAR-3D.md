# RIFTWAR — The Fractured Realms

A free, browser-first 3D fantasy warfare game prototype. The active direction is a third-person, objective-led fantasy battle built around paired dimensional rifts.

## Play

**Deployment URL:** https://riftwar-3d.onrender.com

## Current playable slice

- Third-person 3D battlefield with a dark, moonlit fantasy palette
- Full-rig KayKit fantasy characters: Arcanum Mage, Knight and Rogue; Hollow Court Skeleton Warrior and Skeleton Rogue
- Role-specific animation sets with 75+ clips per character rig
- Forward walk/run, backward walking and left/right strafing selected from actual local movement direction
- Upper-body additive spellcasting, melee, ranged attacks and hit reactions layered over locomotion
- Directional dodge animations for blink, plus jump, block, death, cheer and objective-interaction clips
- World-space foot-bone regression checks for planted-foot contact while the rigged character moves
- Procedural two-bone IK fallback with independent feet and a soft contact shadow, retained if an external model fails
- Kenney Nature Kit trees and Castle Kit siege trebuchets, with original procedural scenery and effects
- Hand-generated ground texture, fog, drifting motes, faction pennants and torchlit keeps
- Three-point capture and Sanctum siege win condition
- Allied and enemy vanguard AI with melee and ranged combat, objective assignments and ranged spacing
- Arc-bolt casting, rift pulse, blink and Aegis ward
- Two linked, view-rendered rift gates with actor and projectile traversal
- Procedural combat audio, footstep audio, hit flash and camera impact feedback
- Desktop keyboard/mouse and mobile touch controls
- No Portal 2 proprietary game assets or Valve C++ source are bundled

## Controls

**Desktop:** WASD to move, mouse to look, hold right-click to aim (the camera shifts to a tighter shoulder view), left-click to cast, Q for rift pulse, Space to blink and Shift to raise a ward. E gives contextual feedback near the rifts.

**Mobile:** virtual joystick to move, drag the right side to look, tap AIM to toggle the shoulder-aim view and use the four spell/action buttons. Landscape orientation is recommended.

## Run locally

Open `riftwar-3d/index.html` through a local static web server. The page imports Three.js and its GLTF loader modules from jsDelivr, loads KayKit character GLBs from the official KayKit repositories and loads Kenney scenery GLBs from the public asset mirror. An internet connection is required. No bundler or build step is currently required.

## Project layout

- `riftwar-3d/index.html` — self-contained 3D browser game.
- `riftwar-3d/ANIMATION-PIPELINE.md` — character rig, locomotion and animation contract.
- `docs/RIFTWAR-3D-DESIGN.md` — design direction, systems and roadmap.
- `docs/SOURCE-REPOSITORY-AUDIT.md` — archive content audit and reuse boundary.
- `CREDITS-RIFTWAR.md` — third-party credits and asset provenance.

The earlier 2D proof of concept remains under `riftwar-web/` for comparison. The 3D build is the active direction.

## Source and asset provenance

The Portal 2 archive has been inspected as a technical reference for paired portal placement, transformed views and traversal concepts. The browser implementation is original Three.js code and does not copy Valve C++ source or bundle Portal 2 game assets. See the source audit for the full reasoning.

The character models are from KayKit Character Pack: Adventures 1.0 and KayKit Character Pack: Skeletons 1.0 by Kay Lousberg, licensed CC0 1.0. Kenney Nature Kit and Castle Kit scenery models remain in use under CC0. See `CREDITS-RIFTWAR.md` for exact assets and sources.

## Current status

This remains an early playable vertical slice rather than a finished production game. The latest character pass replaces the seven-bone placeholder rigs with full humanoid rigs, role-specific animation selection, directional locomotion, spell/attack layering, dodge and hit/death reactions, contact shadows and world-space foot-plant regression checks. Automated desktop and mobile browser tests cover rigged and procedural foot planting, live AI gait, directional movement and role-specific combat animation playback.

Further work remains on bespoke hero/enemy art, deeper combat design, more intelligent squad behaviour, collision and traversal edge cases, map variety, audio design, mobile profiling and repeated visual playtesting.
