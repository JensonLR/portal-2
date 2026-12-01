# RIFTWAR: The Fractured Realms
## 3D game design and technical direction · Version 0.2

### Product direction
RIFTWAR is a free, non-commercial, browser-first 3D fantasy warfare game. It should feel like a small-scale fantasy battle, not a web toy or a generic arena shooter. The defining mechanic is spatial rift warfare: paired gates create tactical routes, let players outflank defenders and turn projectile combat into a spatial puzzle.

The current 3D slice is built in Three.js/WebGL so it can be opened directly in a browser on desktop and mobile. This choice preserves the previously agreed browser platform. It is not a Source Engine mod and does not run the Source runtime.

### World and factions
**The Arcanum** is the old sanctioned order: battlemages, ward knights, artificers and scholars. Their magic is precise, disciplined and defensive. Visual language: deep blue, aged ivory, tarnished gold, cold cyan light and weathered stone.

**The Hollow Court** is a confederation of warlocks, witches and forbidden practitioners. They use curses, bargains, familiars and corruption. Visual language: soot black, bruised crimson, bone, ember and dark organic shapes.

**The Wyrdkin** are ancient beings changed by the fracture. They begin as neutral battlefield creatures and environmental threats. They can become a third playable power after the two-faction loop works.

### Core pillars
1. **The rifts are the game's signature.** Traversal and line-of-sight should change the shape of a fight. The system must support counterplay, not just visual spectacle.
2. **Objective warfare.** Control anchors, open the route to a Sanctum, then destroy its Heart. Eliminations support the objective rather than replace it.
3. **Squad-scale fantasy combat.** The player is a hero in a larger battle, supported by allied troops and threatened by an opposing vanguard.
4. **Clarity under spectacle.** Team identity, attack telegraphs, health, cooldowns and capture state must remain readable.
5. **A coherent handcrafted world.** Environments, silhouettes, effects, sound, UI and lore must belong to the same world.

### Match: The Breach
Three Rift Anchors connect the battlefield. The Arcanum and Hollow Court fight to claim them. Holding all three exposes the opposing Sanctum and allows the team to damage its Heart. Losing control of an anchor can halt the siege and force the battle back into the field.

Intended full match flow:
- **Claim:** secure neutral anchors and establish a frontline.
- **Siege:** use class abilities and rifts to break defensive lines.
- **Breach:** enter the Sanctum, destroy the Heart and survive the defenders' last stand.

### Signature rift system
The browser slice contains two paired gates with a view rendered from the linked exit. It uses a virtual camera transformed through the entry/exit pair and a render target displayed on the portal surface. This follows the broad rendering problem solved by the Portal codebase but is a new Three.js implementation, not copied Valve source.

The full design requires:
- Two stable endpoints with a defined entry/exit transform.
- Camera view through the exit, with recursion depth and performance limits.
- Momentum-preserving traversal for players and permitted objects.
- Projectile passage with correct team, velocity and damage behaviour.
- Placement validation against approved surfaces and map bounds.
- Clear visual/audio cues and a brief safe-exit window.
- Portal disruption, sealing or counter-placement by the opposing team.
- Restrictions for oversized objects and special siege objects.
- No portal placement that creates unavoidable spawn kills.

### Classes and roles
| Class | Faction | Role | Ability direction |
|---|---|---|---|
| Arcanist | Arcanum | Ranged damage / rift control | Arc bolt, rift pulse, blink |
| Ward Knight | Arcanum | Frontline / protection | Aegis, shield rush, rally |
| Hexbinder | Hollow Court | Debuff / area denial | Binding curse, soul snare |
| Coven Witch | Hollow Court | Support / disruption | Familiar, hex field, ally boon |

Future classes: Artificer, Spellblade, Riftkeeper, Warlock, Grave Seer and Wyrdkin Stalker. Every ability must have readable counterplay and a clear role in team fights.

### 3D vertical slice currently implemented
- Third-person camera with desktop mouse look, right-click shoulder-aim, collision-aware camera placement and mobile drag-look/AIM toggle.
- Keyboard movement and mobile virtual joystick.
- Procedural stylised environment with perimeter ruins, causeway, keeps, trees, rocks and rune anchors.
- Animated Kenney human/orc rigs with procedural fallback silhouettes; faction-specific hero and knight adornments are layered over the rigs.
- Three capture anchors, contesting and ownership.
- Allied and enemy vanguard AI with ranged attacks.
- Player arc bolt, rift pulse, blink and Aegis ward.
- Two portal gates with render-target views and proximity traversal.
- Sanctum health, siege pressure, respawn and match end state.

### Known limitations and quality gates
- Characters use animated Kenney CC0 rigs with procedural fallback, not bespoke faction models. Locomotion/attack blending, hit flinches and death playback are now supported, but clips still need retiming, more expressive bespoke upper-body animation and original hero/knight rigs.
- AI assigns squads across available anchors, reacts to nearby enemy pressure, shares focus targets across each faction, faces targets, uses local separation and gives ranged units basic retreat spacing. It still lacks coordinated flanking, cover use, support behaviour and formation orders.
- Portal view rendering is a first implementation; it needs clipping planes, correct portal frustum handling, recursion safeguards and extensive edge-case testing.
- Projectile transfer currently uses a simplified portal velocity flip; robust collision, full orientation and velocity transforms, and edge-case handling remain.
- Touch controls need real-device testing, especially camera look and action reachability.
- Combat currently uses procedural synthesized effects and an ambient drone. The release shell now includes a field guide, pause menu, persistent audio/look/graphics/camera-impact settings, four difficulty presets, match timer, ability readiness HUD, Sanctum health display, match result summary and local career profile. Authored soundtrack, remappable controls and deeper accessibility options remain.
- No authored map variants, destructible environments, interactive siege mechanics or Wyrdkin encounters; static trebuchet props are currently set dressing.
- Visual quality is a procedural prototype and not yet the final art target.

### Roadmap
**0 — 3D proof:** playable third-person battlefield, three capture points, bots, combat, linked portals. Complete as a technical proof.

**1 — release shell:** title flow, field guide, pause/resume/restart, persistent settings, difficulty selection, live ability/siege HUD, match results and local career profile. Implemented; regression coverage in progress.

**2 — combat feel:** robust hit feedback, stagger, melee, class ability kits, telegraphs, cooldown UX, target selection, better squad AI and spawn flow.

**3 — portal engineering:** proper portal clipping, camera transforms, recursion management, projectile/object traversal, placement rules, momentum preservation and enemy counterplay.

**4 — visual production:** replace procedural characters with original rigged models, animation sets, original VFX, environment kits, materials, decals, UI art and lighting pass.

**5 — battlefield depth:** siege equipment, destructible gates, Wyrdkin neutral events, multiple maps, match variants, reinforcements and map-specific mechanics.

**6 — content and polish:** tutorial, class selection, progression, sound/music, accessibility, settings, mobile optimisation and performance budgets.

**7 — multiplayer feasibility:** only after the offline combat is genuinely fun. Evaluate authoritative simulation, networked portal traversal, interpolation, prediction and hosting.

### Technical principles
- Keep the browser build self-contained until it outgrows a single HTML file; then split simulation, rendering, entities, combat, portals, input and UI into modules.
- Use deterministic simulation steps for combat and objective state where practical.
- Profile portal render cost and limit render resolution / recursion based on device capability.
- Never block the main thread with heavy asset loading or expensive per-frame allocation.
- Use original or clearly licensed assets with a provenance ledger.
- Preserve a playable build at every milestone.

### Source and asset reuse policy
The Portal 2 archive is a technical reference only until its provenance and applicable permissions are established. The current repo has no root SDK licence and does not contain the game's 3D asset packages. The official Source SDK 2013 licence is for free, non-commercial modified Valve games running on Source 1; it does not grant a general licence to transplant Source code into a separate Three.js game. The browser prototype therefore reimplements the relevant portal concepts in original code and uses original procedural visuals. See `docs/SOURCE-REPOSITORY-AUDIT.md`.
