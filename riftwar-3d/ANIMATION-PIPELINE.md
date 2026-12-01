# RIFTWAR 3D — Character Animation and Locomotion

## Runtime contract

A visible character must never be allowed to translate across the battlefield without a working lower-body gait.

The production characters use KayKit's full-rig fantasy character packs:
- Arcanum player: Mage
- Arcanum troops: Knight and Rogue
- Hollow Court troops: Skeleton Warrior and Skeleton Rogue

The character loader accepts a rigged GLB only when it contains:
- A verified walk or run/sprint animation clip.
- A recognisable lower-body skeleton with leg bones.
- A usable humanoid skeleton with more than the seven-bone Kenney placeholder rig.

If any requirement is missing, the GLB is rejected for gameplay and the articulated procedural character remains visible. Asset failure is a supported fallback state, not a reason to leave a static character on screen.

## Procedural fallback

The fallback rig has separate upper- and lower-body groups. Each leg is solved as a two-segment chain from hip to foot on every update:
- The stance phase moves the foot backwards relative to the body at the same rate the body advances. This keeps the foot approximately fixed in world space.
- The swing phase lifts the foot, advances it and returns it to the next stance position.
- The knee bends towards the direction of travel.
- Foot orientation follows the movement vector, including backwards and sideways movement.
- Upper-body bob, lean, arm counter-swing and cape motion are driven by the same gait state.

The controller receives local movement direction and measured world speed. It does not infer movement from target distance. A soft contact shadow remains visible under both the rigged model and the fallback.

## Rigged GLB animation

The animation controller selects clips by semantic names. It never substitutes an arbitrary attack, cast or idle clip for locomotion.

Idle, walk and run actions blend by measured movement intensity. Walk/run playback rate follows movement intensity. Holding, attack and ability poses are converted to upper-body additive clips with lower-body tracks removed so they cannot pin the legs in a static pose.

The model's skeleton is inspected at load time. Bone references for the arms, torso and head are resolved by name patterns so spell gestures are not tied to one asset's exact naming convention.

## Combat animation and movement feedback

- Melee, projectile and spell damage trigger an upper-body hit reaction when the asset provides one.
- Death and jump/blink use dedicated full-body clips when available.
- Player footsteps are triggered from the movement gait cadence.
- AI gait is driven by actual displacement during the current frame. Ranged units that hold position or fire from range must return to idle rather than playing a walk cycle while stationary.
- Character meshes cast shadows and retain a soft contact shadow to make ground contact readable.

## Regression gates

The Playwright workflow checks:
- Embedded JavaScript syntax.
- All five KayKit character roles load and expose walk/run clips.
- Every character has a full humanoid rig and identifiable lower-body bones.
- Desktop keyboard movement.
- Lower-body pose changes while moving on the rigged Mage.
- Procedural lower-body pose changes and ground contact during stance.
- Mobile control visibility, aiming, casting and joystick movement.
- Uncaught browser runtime errors.

## Current limitations

The battlefield is a flat plane. The current two-bone fallback solves against a flat ground height and is not yet a slope-aware foot-placement system. If uneven terrain, stairs or moving platforms are introduced, the foot target must be resolved against the ground before the leg chain is solved.

## Asset provenance

KayKit Character Pack: Adventures 1.0 and KayKit Character Pack: Skeletons 1.0 are by Kay Lousberg and licensed CC0 1.0. Kenney Nature Kit and Castle Kit assets remain in use for scenery and siege equipment. See `CREDITS-RIFTWAR.md` for exact source links and third-party notices.
