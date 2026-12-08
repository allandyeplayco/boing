# Boing handoff (for a new Claude in Playbot)

Written 2026-12-08, when Allan moved Boing from claude.ai (cloud Claude Code + a claude.ai project) to **Playbot**, Playco's AI game-dev environment. If you are the Claude picking this up, read this file first, then `CLAUDE.md` (the detailed code map and rules). Together they replace all the chat history you don't have.

## 1. Who you're working with

- **Allan** is a game artist at Playco. He co-created the hit mobile game *Pocket God*. He has helped design games but isn't a full-time designer, and in-game economies are new to him.
- He is **new to Claude**. Explain things plainly, give step-by-step instructions, tell him exactly what to click or run, and skip jargon.
- He tests on his **phone in portrait**. Every change must work and feel right at phone size. On a computer the game shows inside a 390×844 phone frame (Feel `phoneFrame`, keep it on).
- When he's unsure between two versions of a rule, **add a toggle under Feel** so he can compare in play. Don't choose for him.
- He likes Mario-style levels with lots of coins.
- Messages that are just random characters are his cats walking on the keyboard. Ignore them.

## 2. What Boing is

An original one-tap mobile platformer, pitched internally at Playco (work asked employees for new game prototypes). Boing is a round hero who bounces by himself and always moves sideways. The only input is **tap anywhere = slam**.

The mechanic is **decided**. Don't change it without asking Allan. The exact rules are in `CLAUDE.md` → "The mechanic". In short:

- Tap = slam: short hang, straight drop, launch higher than a normal bounce.
- 1st slam goes higher and keeps direction. 2nd slam in a row is a **DOUBLE**: higher still and he **turns around**. Then the chain resets. A normal bounce with no tap also resets it.
- Fast-tap turn: the turning slam only counts if tapped quickly (blue ring shows the window). A quick tap right after a DOUBLE turns him again.
- Pieces: platform, breakable (smash through), tough breakable (2 slams), spring, spikes, coins, goal flag, wall (stops him sideways), elevator (rising deck), Puffbelly boss.

`docs/design-brief.md` is the plain-language description Allan gave ChatGPT. Its feel numbers (peak heights) are older than the current tuning; trust `CLAUDE.md`.

## 3. Where things are

| Path | What it is |
|---|---|
| `index.html` | The whole game: HTML, CSS and JS in one file. No build step. |
| `CLAUDE.md` | Detailed rules, physics units, code map, level format. Keep it up to date when you change the game. |
| `art/boing/spine/` | Allan's Spine rig for Boing (`boing.json/.atlas/.png`). |
| `art/boing/poses/`, `art/boing/game/` | Pose pictures (fallback when Spine isn't loaded). |
| `art/world/` | Painted world pieces (caps, bricks, springs, spikes, flag, coin strip, elevator, Puffbelly). Sources in `art/world/src/`. |
| `art/ui/` | Splash, logo, home background, level-clear popup pieces, buttons, finger. Sources in `art/ui/src/`. |
| `art/story/` | Comic intro panels. Allan's originals in `art/story/src/`. |
| `audio/` | Allan's music and sounds (mp3). Original wavs in `audio/src/`. |
| `tools/` | `check.mjs` (level bot, headless), `pack_sprites.py`, `cut_world.py`, `cut_ui.py`, `make_bricks.py`, `draw.py`. |
| `levels/` | Allan's earliest level codes (historical). |
| `archive/project-folder/` | Art and comparison shots that lived only in the old claude.ai project folder. See its README. |
| `docs/` | Design brief and screenshots. |

## 4. How to run and play it

- **Locally:** from the repo folder run `python3 -m http.server 8000`, then open `http://localhost:8000` on the computer, or `http://<computer's-wifi-IP>:8000` on the phone (same wifi). Opening `index.html` straight from the disk (`file://`) works, but the browser blocks the Spine files, so Boing falls back to pictures. Always test through a server.
- **Dev tools are hidden by default** ("pitch mode"). Hold the level name for 1 second, or add `?dev=1` to the URL, to show Edit/Play, Bot, Feel and the debug line.
- **Check every level is winnable:** `node tools/check.mjs` (needs Node and Playwright with Chromium). On 2026-12-08 all 22 levels came back WIN.
- Physics run at a fixed 120 Hz, so a run is deterministic. The level bot depends on that.

## 5. The levels (22)

The campaign is `CAMPAIGN` in `index.html` (`CAMP_VER` 4). Each level has a `teach` list; the bot checks the level can't be won without those moves.

1 Hop Along · 2 Step Down · 3 Slam Up · 4 Stairway · 5 Drop In · 6 Turnaround · **7 Elevator (bonus room)** · 8 Switchback · 9 Breakers · 10 Smash Stack · 11 Spring Up · 12 Spring Slam · 13 Spike Hop · 14 Spike Drop · 15 Tough Nut · 16 Smash to Spring · 17 Spike Turn · 18 Tough Tower · 19 Spring Maze · 20 Gauntlet · 21 Finale · **22 Puffbelly (boss)**

- **Level 7, Elevator:** a bonus room. Boing lands on a deck between two brick walls and rides it up; bumping a wall stops him, a tap-tap DOUBLE turns him toward the other wall, rows of coins reward crossing back and forth. Allan wants more bonus rooms like this later.
- **Level 22, Puffbelly:** a dragon boss (Allan's idea, 2026-11-26). He fires fireballs, walls shield Boing, and when he gets tired Boing slams onto him 3 times; touching him any other way kills. On the 3rd stomp he pops into coins and the flag springs up. Placeholder art is cut from a ChatGPT concept.
- Level 17's 2-turn shortcut is kept on purpose as the expert 3-star route. Later levels should have expert tricks too.
- Tap tutorials (finger + freeze) show the first time each move appears (Feel `guide`, `guideAlways` on while Allan reviews them).

## 6. Level editor and the "Level code" workflow

1. Turn on dev mode (hold the level name 1 s), tap **Edit**.
2. Drag pieces from the palette, drag to move, use the handle to resize. Undo/Redo buttons, Ctrl/Cmd+Z.
3. Tap **Level code → Copy** to get the level as JSON. Allan pastes that JSON into chat to "bake" his edit into `CAMPAIGN`.
4. To bake it in: replace the matching level in `CAMPAIGN` **by name** (not number; numbers shifted when levels were added), keep its `teach` list, run `node tools/check.mjs`, and confirm with Allan.
5. Edits Allan makes in the editor are saved in his browser (localStorage `sbl_pack`). Bumping `CAMP_VER` pushes a new campaign over saved packs; `campPack()` splices new levels in so his edits survive.

Level format and piece types: `CLAUDE.md` → "Level format".

## 7. Feel settings and Allan's defaults

The **Feel** panel (dev mode) has sliders, toggles and button groups (`FEEL` and `DEF` in `index.html`; saved in the browser under `sbl_feel`). `DEF` holds Allan's tuned feel. The key ones:

- Physics: gravity 2600, bounce 1000, speed 270, slamSpeed 2600, windup 0.04, slamMult 1.29, comboStep 1.06, springMult 1.65, late 0.08, fastTurn on, fastWindow 0.28, quickTurnAny on.
- Look: art `painted`, anchor `wide`, skin `spine`, boingSize 1.5, phoneFrame on, intro `fly`, goalArrow on.
- Open comparisons he set up: `starRule` (slams / goals / coins), `bossHits` (combo / rounds), `turnSfx`, `guideDouble`.

If any physics Feel changes, rerun `node tools/check.mjs`, because level heights were built for these numbers.

## 8. Art pipeline (how Allan likes to work)

- **Who does what:** ChatGPT paints concept screens and pieces → Claude cuts them into tiling game pieces (3-slice caps, tiles, sprites) and wires them in → Allan judges and paints polish. Spell this split out for him; he once found it confusing.
- What worked: Claude zips the current pieces with a README of exact pixel sizes, Allan gives them to ChatGPT, ChatGPT returns them at the same sizes, Claude drops them in.
- **Platform style rule:** every landable top shares one strong cap style. Some platforms stand on brick bases that go down to the world below, layered like old Mario (lower bases in front, higher bases behind and hazier). Breakables and some platforms just float. **No hanging chains.** Keep the space under platforms clear.
- Keep effects (bursts, smoke, stars) out of character pictures; the game draws them.
- Art brief doc (claude.ai, may not open from Playbot): https://claude.ai/artifact/UvbRCNtPxKCcputYxKsy7j

### Spine

- **Boing:** Allan's rig, Spine editor 4.2.43, played with spine-canvas runtime 4.2.120 from jsDelivr (`SPINE_VER` in `index.html` must match his editor's major.minor). Export as JSON + packed atlas into `art/boing/spine/`, facing right, root at the body's bottom. Animations: `air` (scrubbed by vertical speed), `land`, `slam`, `dead`, `win`, `summersault` (plays on a DOUBLE turn or spring bounce). The pose PNGs are the fallback.
- **Puffbelly:** a test cut-out rig (body, arm, wing, cheek; idle/puff/fire/tired/stomped) made from a ChatGPT parts sheet is in `archive/project-folder/boing-boss/puffbelly-spine/`. It is **not** wired into the game. Allan planned to build his own Spine Puffbelly with arm, cheeks + mouth and wing as separate parts.

### AI image generation

- Allan's preference: **ChatGPT's image model (GPT Image) through fal.ai**, at **medium quality** (about 3 to 5 cents an image). Keep it cheap; don't use High unless he asks.
- Models used: `fal-ai/gpt-image-1.5/edit` (default, supports transparency) and `openai/gpt-image-2/edit` (about 5¢, follows "plain white background" better, no transparency). Background removal: `fal-ai/birefnet`.
- In claude.ai his fal key was stored in his cloud environment and injected behind the scenes. **In Playbot it has to be set up again** (see `GETTING-STARTED-PLAYBOT.md`). Never print, commit or save the key.

## 9. Sound and music

Allan made the sounds and music. Full mapping in `CLAUDE.md` → "Sound". The comic intro's beat times in `STORY` are matched to his music and voice lines; keep them in step if anything changes.

## 10. Where it used to be played, and deploying

- **Slam Bounce Lab** (https://claude.ai/artifact/3VmYY2b4mtU6BvSSpGyRNK) was the claude.ai page Allan played on, in a portrait iPhone frame. It **did not sync from GitHub**; each change was republished by hand. It is a claude.ai feature and won't exist in Playbot. Its last version had everything that is now in this repo (including the boss).
- `cloudBoot()` / `window.claude` in `index.html` saved progress to his claude.ai account only when running as that page. Elsewhere it does nothing and saving uses the browser's localStorage. Safe to leave or remove.
- **Planned home: playco.dev.** Playco's `@play-co/web-cli` (npm on GitHub Packages): `playco-web deploy <folder> --name slam-bounce` → `https://slam-bounce.playco.dev`. The folder needs `index.html` at its root (this repo works as-is). Public to anyone with the link; for experiments. Rishav or Chris Wu know how to install it. Playbot may have its own way to publish; check that first.

## 11. Open questions and tabled ideas

- **Boss stomp rule:** Feel `bossHits`, `combo` (3 stomps in a row, default) vs `rounds` (one stomp per rest, knocked back, he gets angrier). Waiting on Allan.
- **Puffbelly art:** placeholder cut-out; Allan's own Spine version not done.
- **Stars vs coins economy:** Feel `starRule` compares "few slams" (default), "3 goals" and "coins buy back slams". Allan wants whatever drives engagement best and wants more coins in levels.
- **Airships** instead of the hot-air balloons in the background (tabled).
- **Horizontal-fly powerup** bought with coins (idea, not built).
- **Shop and social:** the Shop is a "Coming soon" teaser (Jet Boost, Extra Bounce, Golden Boing); no social yet.
- **First-start popup** before play (asked for, not built).
- **More bonus rooms** like the Elevator.
- Japanese translation (greyed out in Settings).

## 12. Git state at handoff

- `main` has the full pitch build (PRs #1 to #6 merged).
- PR #7 (Puffbelly boss, branch `claude/project-thread-8aq97q`) was open; the handoff PR merges it in, so once the handoff PR is merged `main` has all 22 levels.
- Old branches `claude/project-thread-an1rfs`, `-g7pyzo`, `-ds2dun`, `-j6cyi2`, `-piqddx`, `-t2pbul` are fully in `main` (an1rfs and g7pyzo show extra commits only because their work came in through other branches). Safe to delete.
- `boing-pose-drafts`: Allan's first AI pose drafts (7 poses × 2), which he found "pretty bad" before moving to Spine. Not merged; keep only for reference.
- GitHub: repo `allandyeplayco/boing` (private). Claude's GitHub account was `allandyeplayco`; Allan's personal login is `allandye`.
- Allan's Mac folder `~/Documents/GitHub/boing` is **not** a git clone (it's a plain copy). Clone the repo fresh.
