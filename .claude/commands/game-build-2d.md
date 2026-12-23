---
description: "Build or refresh a small 2D game end to end with the workshop agents: research, plan file, one finished sample, parallel art and code, tests, signed APK, handoff."
argument-hint: "<game idea or existing game> [--style <reference>] [--android]"
---

# /game-build-2d

For a solo-sized 2D game that this session builds itself. Large productions stay with `/game-studio`, which delegates.

1. **Research.** Genre rules, the visual reference, platform limits. Write findings with sources and what each one changes. Mark anything unverified.
2. **Ask once.** Art, tone, players, repository. Take sensible defaults for the rest.
3. **Plan file.** Ordered items, each with a check that can fail. This file is the handoff between sessions; tick an item only when its check passes.
4. **Spike the risks.** A signed build on the target platform, and one character at final quality in the real engine.
5. **Slice.** One level from title to clear card, with sound, tests and bots.
6. **Widen in parallel.** `gameplay-engineer`, `ink-artist` and `world-artist` own separate folders. The lead owns shared files and merges.
7. **Look.** Contact sheets of every character, level, card and menu at three screen shapes. Fix what you see, then look again.
8. **Prove.** `brawler-tester` runs everything. Failures go back to step 6 with their output.
9. **Ship.** Build, check the package itself, hand over the file with what was tested and what no one has tested yet.

Only a person gives a playtest verdict.
