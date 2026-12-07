# RIFTWAR 3D — Character Animation and Locomotion

## Runtime contract

A visible character must never be allowed to translate across the battlefield without a working lower-body gait.

The production characters use KayKit's full-rig fantasy character packs:
- Arcanum player: Mage
- Arcanum troops: Knight and Rogue
- Hollow Court troops: Skeleton Warrior and Skeleton Rogue

Each rig exposes 41 humanoid bones, including upper/lower legs, feet, toes and IK helper bones. The five role models use the same semantic animation library, with role-appropriate clips selected at load time.

The character loader accepts a rigged GLB only when it contains:
- A verified walk or run/sprint animation clip.
- A recognisable lower-body skeleton with leg and foot bones.
- A usable humanoid skeleton with more than the seven-bone placeholder rig.

If any requirement is missing, the GLB is rejected for gameplay and the articulated procedural character remains visible. Asset failure is a supported fallback state, not a reason to leave a static character on screen.

## Procedural fallback

The fallback rig has separate upper- and lower-body groups. Each leg is solved as a two-segment chain from hip to foot on every update:
- The stance phase moves the foot backwards relative to the body at the same rate the body advances. This keeps the foot approximately fixed in world space.
- The swing phase lifts the foot, advances it and returns it to the next stance position.
- The knee bends towards the direction of travel.
- Foot orientation follows the movement vector, including backwards and sideways movement.
- Upper-body bob, lean, arm counter-swing and cape motion are driven by the same gait state.

The controller receives local movement direction and measured world speed from actual frame displacement. It does not infer movement from target distance or requested velocity. Walk, run, backward and strafe clip playback rates are calibrated against measured speed, scaled character height and each clip's duration rather than using a fixed animation rate. This keeps foot-cycle cadence aligned with real travel speed during player movement, sprinting and AI locomotion. A soft contact shadow remains visible under both the rigged model and the fallback.

## Rigged GLB animation

The animation controller selects clips by semantic names and role. It never substitutes an arbitrary attack, cast or idle clip for locomotion.

- Mage idle and combat use Spellcasting, Spellcast Shoot, Spellcast Raise and Spellcast Long.
- Knights use a two-handed melee idle, melee attacks and block reactions.
- Rogues use ranged aiming, shooting and reload clips.
- All roles blend idle, walk and run by measured movement intensity.
- Backward movement selects Walking Backwards.
- Aim-locked lateral movement selects Running Strafe Left or Running Strafe Right.
- Blink selects Dodge Forward, Backward, Left or Right from the last local movement direction.
- Holding, attack, ability and hit poses are converted to upper-body additive clips with lower-body tracks removed so they cannot pin the legs in a static pose.

The model's skeleton is inspected at load time. Bone references for the arms, torso and head are resolved by name patterns so spell gestures are not tied to one asset's exact naming convention.

## Combat animation and movement feedback

- Melee, projectile and spell damage trigger alternating hit reactions.
- Knights sometimes use a block reaction instead of a generic hit flinch.
- Death, jump and directional dodge use dedicated full-body clips.
- Player footsteps are triggered from the movement gait cadence.
- Capturing an anchor triggers an interaction animation on the nearest living unit.
- Cheer and interaction clips are available to the game state and covered by animation-trigger regression tests.
- AI gait is driven by actual displacement during the current frame. Ranged units that hold position or fire from range must return to idle rather than playing a walk cycle while stationary.
- The player mesh casts a dynamic shadow. Every actor retains a soft contact shadow; NPC mesh shadow casting is disabled to reduce mobile GPU cost.

## Regression gates

The Playwright workflow checks:
- Embedded JavaScript syntax.
- All five KayKit character roles load and expose walk/run clips.
- Every character has a full humanoid rig, identifiable leg/foot bones and a contact shadow.
- Mage spell, ability, rift, dodge, hit, death, cheer and interaction clips are selected and trigger.
- Knight melee and block clips are selected and triggered on a live unit.
- Rogue ranged and reload clips are selected and triggered on a live unit.
- Live AI troops translate and show lower-body animation changes during the match.
- Rogue backward and left/right strafe clips are selected.
- Rigged lower-body bones animate while the Mage moves.
- A rigged foot remains planted near the ground while the character advances.
- Procedural lower-body pose changes and ground contact during stance.
- Aim-locked left/right strafing and backward movement select the correct locomotion clips.
- Desktop keyboard movement and mobile joystick movement.
- Uncaught browser runtime errors.

## Current limitations

The battlefield is a flat plane. The procedural fallback solves against a flat ground height and is not yet a slope-aware foot-placement system. The rigged models use authored foot contacts and are regression-tested on the flat battlefield. If uneven terrain, stairs or moving platforms are introduced, foot targets must be resolved against the ground before the leg chain is solved.

## Asset provenance

KayKit Character Pack: Adventures 1.0 and KayKit Character Pack: Skeletons 1.0 are by Kay Lousberg and licensed CC0 1.0. Kenney Nature Kit and Castle Kit assets remain in use for scenery and siege equipment. See `CREDITS-RIFTWAR.md` for exact source links and third-party notices.
