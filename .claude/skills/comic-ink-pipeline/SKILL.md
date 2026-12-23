---
name: comic-ink-pipeline
description: "Make cel-shaded, comic-book 2D characters and backdrops from code: vector ink rigs drawn on the GPU, flat two-tone colour, print dots, and streets redrawn at high resolution. Use when building, restyling or fixing code-made 2D art, or when code-made sprites look cheap, blurry or stiff."
---

# Comic ink pipeline

Characters are not images. A character is a set of shapes with joints; a script samples every pose; the GPU draws the shapes. The result stays sharp at any phone resolution and costs no extra art per frame.

## Order of work
1. **One character, finished, first.** Take the lead hero to final quality and look at it at real phone size and at 4x. Do not start a second one until that picture is good. Everything else copies its line weight, shadow rule and dot size.
2. **Prove the renderer before the cast.** Put the finished rig on screen in the engine, in a crowd, and measure draw calls.
3. Heroes, then enemies, then bosses, then people in the street, then props.
4. Backdrops last, using the same ink colour and dot size, so characters and street look printed on the same page.

## The look, as rules
- **Ink:** one near-black with a hue (deep violet or navy), never pure black. Outline of the whole figure 2 to 3 times the weight of inner lines. Lines taper.
- **Colour:** flat base plus exactly one shadow tone, with a hard edge. Shift the shadow's hue toward the scene's cool colour; do not just darken it.
- **Dots:** only in the shadow edge and in large flat areas. Dots live in the character's own space. Screen-space dots crawl when the character moves and look broken.
- **Separation:** street is lower contrast and less saturated than the cast. If a character disappears in a grey-scale screenshot, fix the street.
- **Faces:** eyes carry the acting. Large whites, few shapes, swap whole expressions (neutral, effort, hurt, happy, asleep).
- **Silhouette:** every character is recognisable as a black shape. Different heights and widths beat different colours.

## Data
- Bake a table of transforms: one row per game tick, one group of columns per shape. Store as half floats in a binary file, with a JSON index: animations, row ranges, loop flags, hit frames, hand positions.
- The mesh is static and shared. Only the row changes per instance, so ten of the same enemy are cheap.
- Move names, frame counts and hit frames come from the rules of the game. Art changes must never change a hit frame.
- A phase-two look is a second rig with the same moves, not a tint.

## Checks before calling a rig done
- Contact sheet of every move, viewed as an image by whoever made it.
- Feet on the ground line in every grounded pose; nothing outside the declared box.
- Table size equals rows x columns; every move the rules ask for exists.
- Loops close: the step from last pose to first is no bigger than the other steps.
- Face crops for portraits come from a named point on the rig. When a character lies down or gets into something, the point moves too: look at the crop.

## Traps
- MSAA for 2D does not exist in Godot's Compatibility renderer. Smooth edges in the shader.
- Preload every rig a level needs behind the opening card, or the first appearance hitches.
- Give a repeating dot texture `texture_repeat` on the canvas item, or only one tile shows.
- Generated art is never edited by hand. Fix the generator.
