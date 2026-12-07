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
- Allied and enemy vanguard AI with shared squad focus targets, melee/ranged roles, objective assignments, spacing and basic scenery collision
- Arc-bolt casting, rift pulse, blink and Aegis ward
- Responsive sprint movement with a regenerating Vigour resource, keyboard hold on desktop and touch toggle on mobile
- Short combat hit-stop and escalating kill-chain Aether rewards
- Cinematic desktop bloom, a real-time player shadow, soft contact shadows beneath all actors and quality-aware rendering
- Two linked, view-rendered rift gates with actor and projectile traversal, contextual E-to-transit and anchor/Sanctum interactions
- Procedural combat audio, footstep audio, hit flash and camera impact feedback
- Desktop keyboard/mouse and mobile touch controls
- Pause, restart and return-to-title flow
- Field guide with objective, ability and platform-specific controls
- Persistent settings for volume, look sensitivity, graphics quality and camera impact
- Story, Normal, Hard and Nightmare difficulty presets
- Match timer, ability readiness indicators and Sanctum Heart health
- Match results and a locally saved career record with best victory time
- Automated browser regression checks for animation, locomotion, pause, settings and profile persistence
- No Portal 2 proprietary game assets or Valve C++ source are bundled

## Controls

**Desktop:** WASD to move, mouse to look, hold right-click to aim (the camera shifts to a tighter shoulder view), left-click to cast, Q for rift pulse, Space to blink, hold Ctrl to sprint using Vigour and Shift to raise a ward. E performs contextual actions: travel through nearby rifts, channel an anchor, restore at a friendly anchor or strike/stabilise an exposed Sanctum Heart.

**Mobile:** virtual joystick to move, drag the right side to look, tap AIM to toggle the shoulder-aim view and use CAST, RIFT PULSE, BLINK, WARD, INTERACT and SPRINT. Tap SPRINT to toggle it; Vigour drains while moving quickly and recovers when resting. Landscape orientation is recommended.

## Run locally

Open `riftwar-3d/index.html` through a local static web server. The page imports Three.js and its GLTF loader modules from jsDelivr, loads KayKit character GLBs from the official KayKit repositories and loads Kenney scenery GLBs from the public asset mirror. An internet connection is required. No bundler or build step is currently required.

## Project layout

- `riftwar-3d/index.html` — self-contained 3D browser game.
- `riftwar-3d/ANIMATION-PIPELINE.md` — character rig, locomotion and animation contract.
- `riftwar-3d/RELEASE-COMPLETION-CHECKLIST.md` — explicit release gates and remaining work.
- `docs/RIFTWAR-3D-DESIGN.md` — design direction, systems and roadmap.
- `docs/SOURCE-REPOSITORY-AUDIT.md` — archive content audit and reuse boundary.
- `CREDITS-RIFTWAR.md` — third-party credits and asset provenance.

The earlier 2D proof of concept remains under `riftwar-web/` for comparison. The 3D build is the active direction.

## Source and asset provenance

The Portal 2 archive has been inspected as a technical reference for paired portal placement, transformed views and traversal concepts. The browser implementation is original Three.js code and does not copy Valve C++ source or bundle Portal 2 game assets. See the source audit for the full reasoning.

The character models are from KayKit Character Pack: Adventures 1.0 and KayKit Character Pack: Skeletons 1.0 by Kay Lousberg, licensed CC0 1.0. Kenney Nature Kit and Castle Kit scenery models remain in use under CC0. See `CREDITS-RIFTWAR.md` for exact assets and sources.

## Current status

The project is now beyond its original animation-only proof of concept, but it is not yet a finished release. The current build includes a complete pause/field-guide/settings shell, four difficulty presets, ability and siege HUD feedback, three-anchor capture tracking, contextual rift/anchor/Sanctum actions, match results and a persistent local career record. The character system uses full humanoid rigs with role-specific animation selection, directional locomotion, spell/attack layering, dodge and hit/death reactions, contact shadows and world-space foot-plant regression checks. The latest feel pass adds a stamina-gated sprint, camera response, impact hit-stop, escalating kill-chain rewards, a real-time player shadow and soft contact shadows beneath all actors and desktop magical bloom.

Release work remains on contextual rift/objective interactions, stronger squad behaviour, collision/navigation, portal edge cases, full-match balance, original music and ambience, loading/error states, accessibility, real-device testing and production deployment verification. The release checklist records each gate and must be updated as work is completed.
