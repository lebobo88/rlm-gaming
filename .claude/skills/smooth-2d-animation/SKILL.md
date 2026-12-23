---
name: smooth-2d-animation
description: "Make 2D game animation smooth on 60, 90 and 120 Hz screens without changing the rules: blend between fixed ticks, snap and settle poses, springs for hair and cloth, micro animation. Use when motion looks choppy, floaty, stiff or lifeless, or when adding idle detail."
---

# Smooth 2D animation

Smooth means two different things, and both are needed: new pictures on every screen refresh, and poses that ease the way a body does.

## Split rules from picture
- Rules run in a fixed `tick()` at 60 a second and are the only thing that decides hits. They are seeded, so tests replay.
- `render(alpha, dt)` runs once per drawn frame. It blends the last two ticks for position, height, camera, shots and effects. It never changes a rule value.
- Before each tick store the previous values. After a teleport, respawn or cut, store again so nothing streaks across the screen.
- Run springs after the tick at a fixed step, then blend their result. A spring stepped by frame time explodes on a slow phone.

## Pose timing
- A hit snaps: 2 to 3 ticks into the pose, overshoot, then settle. Walking and idling blend over 6 to 7 ticks. One blend time for everything looks like rubber.
- Anticipate, strike, hold. The held pose is what the player sees; keep breathing inside it.
- Hit-stop freezes the two fighters, never the whole street, effects or screen.
- Do not smooth everything. Comic motion is snap and hold; an even glide reads as floating.

## Micro detail, cheapest first
1. Breath, blink at uneven times, eyes that follow the nearest threat.
2. Drag on hair, scarves, aprons, tails: springs driven by the body's speed.
3. Squash on landing and turn, lean into a run, shiver when hit.
4. One idle fidget that belongs to that character only.
5. Feet: dust on start, stop and landing.
6. Expression changes with health and with what just happened.

Give each instance its own time offset, or a crowd breathes in step.

## Proof
- Test: draw four pictures per tick while walking. No step is larger than a quarter tick allows, and every picture moves.
- Test: loops close without a jump.
- Look at a strip of consecutive frames of the attack at full size. A single screenshot cannot show timing.
- State plainly that smoothness on a phone is unknown until somebody runs it on that phone.
