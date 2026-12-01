# RIFTWAR 3D — Character Animation and Locomotion

## Runtime contract

A visible character must never be allowed to translate across the battlefield without a working lower-body gait.

The character loader accepts a rigged GLB only when it contains:
- A verified `walk` or `run`/ `sprint` animation clip.
- Recognisable lower-body bones for legs, knees, calves, shins, feet or ankles.

If either requirement is missing, the GLB is rejected for gameplay and the articulated procedural character remains visible. Asset failure is a supported fallback state, not a reason to leave a static character on screen.

## Procedural fallback

The fallback rig has separate upper- and lower-body groups. Each leg is solved as a two-segment chain from hip to foot on every update:
- The stance phase moves the foot backwards relative to the body at the same rate the body advances. This keeps the foot approximately fixed in world space.
- The swing phase lifts the foot, advances it and returns it to the next stance position.
- The knee bends towards the direction of travel.
- Foot orientation follows the movement vector, including backwards and sideways movement.
- Upper-body bob, lean, arm counter-swing and cape motion are driven by the same gait state.

The controller receives local movement direction and measured world speed. It does not infer movement from target distance.

## Rigged GLB animation

The animation controller selects clips by semantic names. It never substitutes an arbitrary attack, cast or idle clip for locomotion.

Idle, walk and run actions blend by measured movement intensity. Walk/run playback rate follows movement intensity. Holding, attack and ability poses are converted to upper-body additive clips with lower-body tracks removed so they cannot pin the legs in a static pose.

A model that does not meet the rig contract remains on the procedural fallback.

## AI movement

AI gait is driven by actual displacement during the current frame. Ranged units that hold position or fire from range must return to idle rather than playing a walk cycle while stationary.

## Regression gates

The Playwright workflow checks:
- Embedded JavaScript syntax.
- Desktop start and keyboard movement.
- Lower-body pose changes while moving.
- Ground contact during a stance phase while the body advances.
- Mobile control visibility, aiming and casting.
- Mobile joystick movement.
- Uncaught browser runtime errors.

## Current limitations

The battlefield is a flat plane. The current two-bone fallback solves against a flat ground height and is not yet a slope-aware foot-placement system. If uneven terrain, stairs or moving platforms are introduced, the foot target must be resolved against the ground before the leg chain is solved.

## Asset provenance

The existing human and orc models are from Kenney's Mini Dungeon pack and are CC0. The procedural fallback is original project code. No paid animation assets are required for the current pipeline.
