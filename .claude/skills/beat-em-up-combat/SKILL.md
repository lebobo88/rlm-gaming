---
name: beat-em-up-combat
description: "Rules, numbers and tests for a side-scrolling beat-'em-up: hits, depth, hit-stop, crowds, grabs, partner AI, bosses, touch controls. Use when designing, tuning or debugging a belt-scrolling brawler."
---

# Beat-'em-up combat

Starting numbers at 60 ticks. Tune from play, not from taste.

| Thing | Start |
|---|---|
| Depth tolerance of a hit | 14 px of a 72 px street; bosses 20 |
| Hit-stop light / heavy / last hit | 4 / 8 / 12 |
| Hitstun light / heavy | 18 / 26 |
| Input buffer / combo window | 8 / 20 |
| Enemy warning before it can hurt | 24 or more |
| Knockdown / safe time after getting up | 40 to 70 / 30 |
| Enemies on screen | 6 |
| Attack tokens easy / normal / hard | 1 / 2 / 3 |

## Rules that make it fair
- Nobody attacks from off screen. Two engage slots a side per hero; the rest circle.
- Tokens decide who may attack. Without them difficulty is just crowd size.
- Each enemy asks a different question (shield, jumper, thrower, helper, heavy). A masher must do clearly worse than a player who answers.
- Repeated knockdowns make an enemy get up armored, which breaks loops.
- The special costs a meter, or health when the meter is empty.
- Partner AI drives the same virtual pad as a person, does less damage, never takes the boss's last hit, leaves food for a hurt player and walks over when a team move is ready.

## Two players, split when apart
- One picture while together. Tear it past about 70% of the screen width and join below 50%, so it does not flicker.
- Treat each view as one half of a full-width camera and slide from there. Then nothing jumps at the moment of tearing.
- Every "is it on screen" rule must ask both views: spawns, off-screen attack bans, culling, hazards. Count attack turns per player while apart.
- Limit how far players can part, pull a straggler into a boss fight, and give one player the whole page when the other is out.
- Godot: two SubViewports sharing `world_2d`, with parallax copies per view on their own visibility layers.
- Bots should finish every level in forced split.

## Touch
- Read each finger by its index; the stick and a button must work together.
- Test with fake fingers: hold the stick and press each button. Check the state every rules tick, not every drawn frame, or a slow machine misses the punch.
- Attack beside an item picks it up. Clear items before testing attack.

## A reason to play again
- Short game, small team: shuffle before you add. Give each fight a cost, keep the total, change the mix. Never bring in an enemy before the level that introduces it. Keep the authored order as seed 0, for tests and as an option.
- One seed per run, saved with it and sent to a linked player. Draw from it in a fixed order.
- Bookmark every level start. People on phones stop in the middle.
- Three goals a level (clean, quick, one that teaches a move) beat a bigger score number.
- Survival mode from existing parts: one screen, half a minute, pick one of three helpers, health carries over. Measure whole runs with a careful bot and a tap-only bot; the first should just get through, the second should fall past the middle.
- Teach on the first level, one line at a time, moving on when the player has done it. Name the button they are really holding.

## Ends of fights, where bugs hide
- Boss and player fall in the same second. A thrown thing wins after everybody is down. Decide it is a win, and stop the countdown.
- A tap left over from the fight must not buy a continue. Ignore input for most of a second and clear the pad when somebody goes out.
- An enemy that walks to the player's own position can stop outside the arena, unhittable, when the player hugs the edge. Clamp the target inside.
- An enemy that blocks the front needs a slow way through for people who only tap, or a lone player gets stuck.

## Tests that pay
- Unit test per row of the combat table, seeded.
- Bots play every level for each hero and difficulty; report time, damage, continues, stuck waves.
- A masher bot as a control.
- Bot results are not playtests. Only a person can say it is fun.
