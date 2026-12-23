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

## Tests that pay
- Unit test per row of the combat table, seeded.
- Bots play every level for each hero and difficulty; report time, damage, continues, stuck waves.
- A masher bot as a control.
- Bot results are not playtests. Only a person can say it is fun.
