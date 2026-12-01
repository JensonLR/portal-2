# RIFTWAR — Release Completion Checklist

## Product definition

RIFTWAR: The Fractured Realms is a browser-first, single-player 3D fantasy objective-war game. The player fights as the Arcanum's battle-mage alongside an AI vanguard against the Hollow Court. The signature mechanic is the paired dimensional rift network. The first complete release is a self-contained campaign battle called **The Breach**, with four difficulty presets and repeatable match records.

This release is intentionally offline/single-player. Online multiplayer, matchmaking, accounts, live services and monetisation are not part of the first release. The player's career profile is stored locally on the device.

## Release gates

### Product and onboarding
- [x] Clear title screen and premise.
- [x] In-game field guide covering objective, desktop/mobile controls, abilities and frontline roles.
- [x] Pause menu with resume, restart and return-to-title actions.
- [x] Settings panel with persistent master volume, look sensitivity, graphics quality and camera-impact options.
- [x] Four difficulty presets: Story, Normal, Hard and Nightmare.
- [x] Difficulty is selected for the next match, not changed mid-match.
- [x] Persistent local career profile: matches, wins, losses, kills, deaths and captures.
- [x] End-of-match results summary: kills, deaths, captures, team damage, rift uses and match duration.
- [x] Live ability readiness/cooldown indicators and match timer.
- [x] Sanctum Heart health is visible during siege.

### Core game
- [x] Three capture anchors with contested ownership and a clear siege transition.
- [x] Allied and enemy vanguard with melee and ranged roles.
- [x] Reinforcements with difficulty-aware pacing and enemy strength.
- [x] Arc Bolt, Rift Pulse, Blink and Aegis abilities.
- [x] Paired rift traversal for the player, troops and projectiles.
- [x] Contextual E interactions: channel enemy/neutral anchors, restore at friendly anchors, transit through paired rifts and strike/stabilise exposed Sanctum Hearts.
- [x] Shared squad focus targets, nearest-threat fallback, knight melee engagement and ranged-unit spacing/retreat.
- [ ] Coordinated flanking, regrouping, support behaviour and formation orders.
- [ ] Clear, fair spawn protection and player respawn feedback.
- [ ] Full match balance pass across all four difficulties.
- [ ] Win/loss conditions verified through complete matches rather than only unit tests.

### Presentation and audio
- [x] Full-rig KayKit characters for the player and both factions.
- [x] Directional walk/run/backward/strafe animation selection.
- [x] Role-specific melee, ranged, spell, hit, block, dodge and death animation triggers.
- [x] Rigged and procedural planted-foot regression checks.
- [x] Soft contact shadows for every actor and reduced NPC shadow cost on mobile.
- [x] Procedural combat sound effects and ambient drone.
- [x] Original adaptive procedural ambient score, battlefield wind layer and synthesized combat effects.
- [ ] Authored multi-track soundtrack and bespoke faction/region ambience.
- [ ] Additional combat telegraphs, readable hit confirmations and enemy attack anticipation.
- [ ] Full visual consistency pass for character silhouettes, VFX, materials, environment dressing and UI.
- [x] Live character-asset progress indicator and articulated fallback when downloads fail.
- [ ] Full-screen loading/transition presentation and explicit retry controls for failed external assets.
- [ ] Final camera, animation timing and impact tuning from visual playtesting.

### Technical quality
- [x] Automated embedded JavaScript syntax validation.
- [x] Desktop and mobile browser smoke tests.
- [x] Automated full-rig and animation trigger tests.
- [x] Rigged and procedural foot-plant regression tests.
- [x] Live AI gait regression test.
- [x] Pause, settings, difficulty, guide, result-summary and profile-persistence tests.
- [x] Basic player/troop collision against trees, rocks and fortress footprints; projectiles are blocked by trees, rocks and keeps.
- [ ] Full navigation/pathfinding around all significant scenery and portal-aware route planning.
- [ ] Portal edge-case tests for repeated traversal, projectiles, actors, and camera orientation.
- [ ] Real-device mobile testing at small phone and tablet sizes, including thermal/performance checks.
- [ ] Browser compatibility pass for Chrome, Edge, Firefox and Safari.
- [ ] Accessibility pass for keyboard navigation, reduced motion, contrast and scalable UI.
- [ ] Asset loading resilience and CDN outage handling.
- [ ] Security and privacy review of the final hosting configuration.
- [ ] Separate the game into its own clean repository before public release; do not publish the unrelated Portal 2 source archive as part of the game distribution.
- [ ] Verify the production Render service is connected to the intended branch and that the exact tested commit is live.

## Current milestone

The game has moved beyond the original animation-only proof of concept. The release shell now includes a pause system, field guide, persistent settings, four difficulty presets, match results, a local career profile, live ability status and siege-health feedback.

The remaining unchecked gates are deliberate release work. They must be implemented and tested before describing RIFTWAR as a finished product. Passing the current automated checks does not by itself establish a production-ready release.
