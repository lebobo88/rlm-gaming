---
name: game-voice-and-sound
description: "Add generated voices, sound effects and street ambience to an offline game with ElevenLabs or a similar service: casting, prompts, cutting many lines from one take, levelling, checking without ears, and playing it so voices never pile up. Use when a game needs voice-over, barks, announcer lines, better hit sounds or background ambience, or when audio feels thin, late, repetitive or messy."
---

# Game voice and sound

Generate once, keep the original takes in the repository, ship ordinary audio files. The game never calls the service, so it works offline and needs no key.

## Before spending
- Credits belong to the user. Get a yes, check the balance, count the characters, say the cost.
- A generation call charges every time. Never repeat one because it looks stuck: poll the first one.
- Keep names, addresses and unreleased plot out of prompts and project titles where they are not needed.
- Voices come from the service's list or a designed voice. Never imitate a real person or a known character.

## Script and casting
- Cast against each other: age, pitch, accent and pace should tell two characters apart with the screen off.
- Barks are 1 to 4 words. Put one stage direction in brackets before each line. Capitals carry stress.
- Write what is spoken the same as what is shown. If a line must change to be understood, change the shown text too.
- Record grunts separately from words: three efforts and two yelps per hero, two takes. Players hear these more than anything else.

## One take, many lines
- Put a character's whole script in one generation with `[long pause]` between lines. The voice stays the same person and it costs the same.
- Cut on silence, using the returned word times only as a guide; they can be wrong by half a second. Keep 30 ms before and 100 ms after.
- An acted pause inside a line can look like a gap between lines. Check any cut much shorter than its text.
- Store who, voice id, prompt, take and cut points in one JSON file, and rebuild every game file from it with one command.

## Sound effects
- Ask for one sound, close, dry, no music, with a length. Order 3 to 4 takes and ship 2 or 3 of the ones that start at once.
- Trim to the attack: a hit that starts 40 ms late feels like lag. High-pass, level by loudness and not by peak, then round off only the peaks.
- Replace what the player hears most (heavy hits, knockouts, breaking things). Quick interface ticks are often better synthesised.
- Ambience: 15 seconds, end cross-faded into the start, mixed so quietly it is missed only when gone.

## Music
- Ask for real instruments, a tempo, "no fade out" and what it must not sound like. One shared band across the game, one twist per level.
- Order about 80 seconds. Find the loop by matching the end of the song to an earlier bar, melt 90 ms across the join, and store where it jumps back to, so the opening plays once.
- Check loudness (about -14 LUFS), the jump in level over the join, gaps and total size.

## Playing it
- One speaker at a time. Rank lines: 0 chatter (dropped if anyone speaks), 1 matters in the fight, 2 story, boss and announcer (cuts in, or waits its turn).
- Music steps back about 7 dB for story and 3 dB for chatter, fast down and slow up.
- Grunts use their own player and stay silent while someone talks. Never on every punch: about 1 in 10 light swings, half the big ones.
- Never play the same take twice running. Give voices their own volume setting, and keep all words readable on screen.
- Stop the line when the player skips, and drop typing blips while a voice speaks. Lengthen scenes that end before their line does.

## Proof without ears
- Transcribe every cut file with a local speech model and compare it with the script. Accents cause small misses; a missing word means a bad cut.
- Measure loudness, start delay, clipping and loop seams for every file.
- Tests: every line in the story data has a file; chatter cannot cut a boss line; nothing is left waiting after a skip.
- Log what the game plays and mix a clip from that log. It shows late, missing and overlapping lines.
- None of this tells you whether it sounds good. Say plainly that nobody has listened yet until somebody has.
