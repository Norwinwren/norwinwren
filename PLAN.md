# PLAN: Döner game (2026-12-25)

**Goal:** a finished, funny shop game that can be sold on Steam and that streamers want to play.
**Second goal:** spend as few tokens as possible. If a task helps neither goal, don't do it.
Ideas are in IDEAS.md. If PLAN.md and an older note disagree on order, PLAN.md wins.

## Rules for every step (Claude Code)
1. Do only the step the user names. Read PLAN.md and the source files that step lists, nothing else unless needed.
2. Work and test in fast mode. No packing, no graphics work, no voice recording before step 7.
3. Test with text results from tools/playtest.js. One screenshot per step at most.
4. Make all changes of a step first, then test once, then fix everything found in one go.
5. New lines: subtitle text only. Voices are recorded once, in step 7.
6. Same bug still there after 2 tries: stop and tell the user.
7. Back up game/src before each step. At the end, tick the step here and add at most 3 lines of notes.
8. Tell the user in 3 sentences what to try, with the exact file or address. One next step only.
9. Think ahead without being asked: if there is a cheaper, faster or better way to reach the goal, say so in one sentence and use it. If it changes what the game is, or deletes something, ask first.

## Steps, in order
- [x] **1. Fast mode.** Same game and same code, with a switch: `http://localhost:5188/?fast`.
  In render.js, draw directly with `r.render(scene,camera)` instead of the composer; shadows off; pixel ratio 0.6. In main.js, keep that pixel ratio on resize.
  Lines without a recording must show as subtitles and never block. Add a double-click starter "Fast test.command" that runs tools/dev.mjs and opens the address in Brave.
  Shorten "Döner HANDOFF.md" to one page and put the old one in archive/, because it is read in every new chat.
  Files: render.js, main.js, audio.js, tools/dev.mjs.
  Done 2026-12-25: about 5x less time per picture (6.6 instead of 36.6 ms). audio.js and dev.mjs needed no change.
  Lines without a recording already worked; `PT.silent()` in tools/playtest.js checks it.
  Not in fast mode: blur, glow, and the red hurt and drunk screen effects.
- [ ] **2. Core rules, all together** (they share the same code: money, day, level).
  **New 2026-12-25: read LEVELS.md first. Its table replaces the numbers in the next line (new shop per level, targets, times, prices, ingredients).**
  100 € reachable and easier in level 1; 5 levels of about 4 min, saved, dying repeats only that level; harder step by step; gun locked until level 4, also in the shoot-out event; streamers from level 2.
  Files: game.js (`pay`, `GOAL`, `BILLS`), events.js (`draw`, `closing`, `LEVELS`, `GAPS`, `director`), main.js, tools/playtest.js.
- [ ] **3. USER PLAYS fast mode, 10 min.** Says what was fun, boring or unfair. Fix that before adding anything.
- [ ] **4. Base for all hands-on jobs.** Leave the counter, one "use" key for objects, drawers that open. Prove it with 2 jobs: wipe tables, find weird items in drawers.
- [ ] **5. Content on that base.** User first picks about 10 ideas from IDEAS.md. Build in this order: drinks and çay, toilet, Gesundheitsamt, slot machine and Ordnungsamt, phone quick-time events, customers who remember you, upgrades and döner machine, challenges.
- [ ] **6. USER PLAYS all 5 levels.** Cut what isn't fun. After this: no new ideas in version 1. Decide the final name here (Ahmed's or Umut's), because signs and voices depend on it.
- [ ] **7. Make it pretty, once.** Graphics, character designs, outfits, then record all voices.
- [ ] **8. Full-quality test.** Speed, bugs, one full playthrough, then pack.
- [ ] **9. Release check.** Permission from real people shown in the game, rights for the ringtone, age rating (gambling, child scene, gun), contest rules.
- [ ] **10. Launch.** Steam page, streamers, TikTok contest, Umut's Döner certificate.

Parked until step 7: the Marli and Ali face drafts. Parked until after launch: multiplayer.
