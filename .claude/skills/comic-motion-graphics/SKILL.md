---
name: comic-motion-graphics
description: "Design and build comic-book motion graphics in a game: inked sound words, bursts, close-up panels, speed lines, impact frames, speech bubbles, versus and chapter cards, page wipes. Use when adding POW-style effects, title cards, transitions or panel cutscenes, or when effects feel generic, cluttered or tiring."
---

# Comic motion graphics

The page reacts to the fight. Every graphic answers one question for the player: how hard, who, where, or what next. If it answers none, cut it.

## Kit
| Piece | Used for | Life |
|---|---|---|
| Sound word on a burst | every hit; size and spikes follow force | 20 to 40 ticks |
| Small word, no burst | steps, whiffs, things in the street | 15 to 25 |
| TAP TAP TAP at the screen edge | someone coming from off screen | while they come |
| Three close-up panels | boss defeat, big finisher | about 1 s |
| Impact frame (two flat colours) | the heaviest hit only | 2 to 4 ticks |
| Speed lines | specials, team moves | under 0.5 s |
| Bubble with a tail that follows | lines of dialogue | reading time |
| Caption box | narration | reading time |
| Chapter, versus, phase-two and clear cards | structure | 1 to 3 s |
| Page turn, print dots, torn strips | moving between screens | about 0.5 s |

## Motion recipe
Scale from 0.4 to 1.15 to 1.0 in about 8 ticks, tilt 3 to 8 degrees, letters staggered by one tick, hold, then leave fast. Entrances slower than 12 ticks feel late to the hit.

## Keep it readable
- The fighters win the space. Draw words behind the characters and above their heads. Three words at most; a loud one clears quiet ones.
- During a fight, dim the scenery behind the characters, fade the foreground, move speech beside the portraits, and hold notes and chatter until it is quiet. Full strength returns between fights.
- Give outline colour one meaning (red: a hit is coming). Put a coloured ring under each player. Explain the marks on one help page.
- Save the biggest panels for bosses. Give ordinary wave endings a small strip along the top.
- Measure it: draw a moment with and without effects and count how much of the fighters is hidden. Aim for under 8% from effects. Compare like with like: same controls on screen, and fades given time to finish.
- Touch buttons can hide more than the effects do. Turn each one into a thin outline while a fighter stands behind it.
- Rank the pieces. One loud thing at a time: a card hides words, a big word hides small ones. Cap the number of words on screen.
- Give each kind of word a minimum gap, so a fast combo does not stack ten.
- Words sit above and behind the point of impact, never on a face, an enemy's warning pose or a thumb.
- Queue scenes: knockout, then payoff, then score. Photograph each beat; overlapping cards are the most common fault.
- Fit long text to its box by measuring it. Test the longest name in the game.
- Close-up views must not draw the sound words again. Put words on their own visibility layer.
- Reuse the game's live characters inside panels instead of pictures of them.

## Safety and comfort
- One shared limiter for every full-screen flash: at most two in any second, none when flashes are off. Test it.
- Shake and flash each have a setting. The game stays readable with both off.
- Touch controls fade while a card covers the play.

## Style credit
Take the approach of a reference, never its lettering, panels, names or layouts.

## Look at it
Capture by event (first knockout, phase two, clear), not only by time, at 20:9, 16:9 and 4:3.
