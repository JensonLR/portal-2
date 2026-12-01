# RIFTWAR: The Fractured Realms
## Game design brief · Version 0.1

### High concept
A dark-fantasy objective warfare game in which two magical powers fight over a fractured kingdom. Its defining mechanic is a pair of linked rifts that alter movement, projectile paths and tactical access across the battlefield. The portal system is a battlefield tool, not merely a travel shortcut.

**Player fantasy:** be a battle-mage whose decisions reshape the fight. Hold the line with your vanguard, outmanoeuvre the opposing coven, and turn the enemy's own assault into a disaster.

**Format:** free personal project; browser-first playable prototype. The current implementation is a 2D top-down vertical slice designed to validate the core loop before any larger engine or 3D commitment.

### Setting
The old kingdom was held together by three ancient Rift Anchors. When the Crown shattered, the anchors began pulling distant places into the same wounded reality.

- **The Arcanum:** the old sanctioned order. Disciplined spellcraft, wards, battlemages and engineered arcana. Their visual language is aged ivory, tarnished gold, cold blue and dark stone.
- **The Hollow Court:** a coalition of warlocks, witches and forbidden practitioners. Curses, bargains, corruption and living magic. Their visual language is soot black, bruised crimson, bone and ember.
- **The Wyrdkin:** an older people shaped by the fracture. Initially neutral NPCs, monsters and environmental forces. A later expansion can explore them as a third playable power.

Witches are not a separate joke faction or a generic synonym for evil. They are a respected discipline within the Hollow Court with their own covens, rites and tactical identity. Likewise, the Arcanum should contain more than elderly wizard archetypes: battlemages, artificers, wardens and scholars.

### Core pillars
1. **Rifts change the battle.** A linked pair can create a flank, rescue a teammate, redirect a spell or let a push bypass a choke point.
2. **Objective warfare over deathmatch.** Teams win by controlling territory and breaking the enemy stronghold, not simply farming eliminations.
3. **Readable tactical chaos.** Spectacular magic must remain legible: team colours, clear telegraphs, distinct silhouettes and understandable cooldowns.
4. **A living fantasy war.** Reinforcements, siege pressure, contested anchors and shifting routes make the map feel like a battle rather than an empty arena.
5. **A coherent world.** Factions, classes, maps, UI, sound and progression should all feel like parts of the same original setting.

### Match concept: The Breach
Two teams fight across a contested region containing three Rift Anchors. Capturing all three exposes the enemy Sanctum. Once exposed, the team can damage its Heart. The opposing team can interrupt the siege by retaking an anchor. The current browser slice simulates this loop with AI-controlled vanguards and a player battle-mage.

A full match should eventually have three phases:
- **Claim:** scout and capture neutral anchors.
- **Siege:** use rifts and class abilities to break defensive lines and escort a push.
- **Breach:** enter the Sanctum and destroy its Heart while defenders attempt a last stand.

### Signature rift system
The intended full system is a two-endpoint spatial link with deliberate constraints:
- Rifts can only be placed on authored anchor surfaces or approved world geometry.
- Traversal preserves momentum with a small exit safety window to prevent instant re-entry loops.
- Projectiles can cross and retain their team, damage and trajectory rules.
- Heavy siege objects have mass/size restrictions; some may be blocked or require an upgrade.
- Enemy players can contest, disrupt or temporarily seal a portal.
- Portal placement has a cost, cooldown and clear visual/audio feedback.
- Rifts are tactically powerful but never provide an unavoidable spawn kill or uncounterable route.

Prototype rule: right-click rune stones to place or relocate the two endpoints. Player movement and spell projectiles can traverse the link. This is a simplified 2D interpretation, not a port of Portal's implementation.

### Initial roles and classes
Start with four class archetypes; ship two in the first substantial playable milestone.

| Class | Faction | Battlefield job | Signature ability |
|---|---|---|---|
| Arcanist | Arcanum | Ranged damage / portal control | Arc bolt and rift overcharge |
| Ward Knight | Arcanum | Frontline / protection | Aegis dome and shield rush |
| Hexbinder | Hollow Court | Debuff / area denial | Binding curse and soul snare |
| Coven Witch | Hollow Court | Support / disruption | Familiar, hex field and ally boon |

Later options: Artificer, Spellblade, Riftkeeper, Warlock, Grave Seer and Wyrdkin Stalker. Each class must have a clear team role and counterplay. Avoid designing classes as a list of unrelated cooldowns.

### First playable slice (implemented)
- Responsive canvas battlefield with keyboard, mouse and touch controls.
- One player-controlled Arcanist.
- Basic allied and enemy vanguard AI.
- Three neutral capture anchors with contesting and ownership.
- Projectile combat, health, mana, blink and ward.
- Two linked rift endpoints on marked rune stones.
- Sanctum exposure and win/loss condition.

### Known prototype limitations
- 2D top-down simulation, not a third-person 3D action game.
- Local single-player only; no networking or matchmaking.
- AI is intentionally simple and not yet a competent tactical opponent.
- Rifts are a basic teleport link; they do not yet support momentum physics, line-of-sight validation, object mass or portal disruption.
- Art is procedural canvas drawing, not final character or environment art.
- No sound, accessibility settings, save system, tutorial sequence or persistent progression.
- Balance values are placeholders and need repeated playtesting.

### Development roadmap
**Milestone 0 — playable proof (current):** prove that moving, casting, capturing and using rifts is understandable and fun.

**Milestone 1 — combat feel:** add distinct class kits, melee, readable hit reactions, dodge/telegraph rules, better bot behaviour, damage feedback and a short tutorial.

**Milestone 2 — battlefield identity:** replace procedural placeholder geometry with original hand-authored environment art; add sound, music, VFX, map landmarks, destructible gates and siege props.

**Milestone 3 — match depth:** add reinforcement waves, resource pickups, neutral Wyrdkin threats, match timer/overtime, team composition and map variants.

**Milestone 4 — multiplayer investigation:** only after the single-player loop is fun, assess authoritative server simulation, latency-safe rift traversal, session hosting and browser networking. Do not bolt multiplayer on before the combat model is stable.

**Milestone 5 — presentation and polish:** settings, remappable controls, touch tuning, accessibility, performance testing, onboarding and proper end-of-match flow.

### Technical direction
The current browser build uses a dependency-free HTML Canvas 2D implementation to make the game immediately testable on desktop and mobile. Keep gameplay code modular as the prototype grows (simulation, entities, combat, rifts, UI, input and rendering should become separate modules).

The parent repository contains a large Source engine development archive and Portal gameplay source. It is not a browser runtime. Use it only as a technical study reference unless building a separate Source-engine mod with the required SDK/toolchain. Do not paste Valve source into the browser build or repackage proprietary Portal assets. The browser prototype should express the high-level design with original code and original fantasy presentation.
