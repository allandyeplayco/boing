# Getting started with Boing in Playbot (for Allan)

A short checklist. Do these in order. You don't need to understand the code; Claude in Playbot will do that part.

I (the old Claude) don't know exactly what Playbot's screens look like, so where a step says "in Playbot", look for the closest button, or ask Playbot's Claude or a teammate where it is.

## 1. Before you leave claude.ai (5 minutes)

- [ ] **Merge the handoff pull request** on GitHub. Open the PR link Claude sent you, scroll down, click the green **Merge pull request** button, then **Confirm merge**. After that, the repo `allandyeplayco/boing` has everything: the game, all 22 levels (including the Elevator and the Puffbelly boss), your art, and the files from the old project folder.
- [ ] **Download anything else you want to keep** from claude.ai. The Slam Bounce Lab page and the project chat won't come with you. Your uploads (sounds, zips, pictures you sent in chat) are your own files; if you deleted any of the originals from your Mac, download them from the project now.
- [ ] Optional: in Slam Bounce Lab, copy any level you edited but never sent to Claude (dev mode → Edit → Level code → Copy) and paste it into a text file.

## 2. Get Boing into Playbot

- [ ] In Playbot, connect your GitHub account (if it asks) and open or import the repo **allandyeplayco/boing**. If Playbot can't see it, the repo may need to be shared with your Playbot/GitHub account: on GitHub open the repo → **Settings** → **Collaborators** → add your work account.
- [ ] Note: your Mac folder `Documents/GitHub/boing` is a plain copy, not linked to GitHub. Don't work from it; use the repo.

## 3. Your first message to Playbot's Claude

Copy and paste this:

> I'm Allan, a game artist. This repo is Boing, my one-tap platformer prototype. Please read HANDOFF.md and CLAUDE.md first, then tell me in plain language how to play the game here and what you'd suggest we do next. I'm new to Claude, so explain things step by step.

- [ ] Ask it to **run the game** so you can play it, and to give you a link you can open on your **phone**.
- [ ] Ask it to run the level check (`node tools/check.mjs`). All 22 levels should say WIN.

## 4. Set up image generation again (fal.ai)

In claude.ai your fal.ai key was stored in your cloud environment. Playbot won't have it.

- [ ] Ask Playbot's Claude (or a teammate) **where Playbot keeps secret keys** (often called "secrets" or "environment variables").
- [ ] Put your fal key there under the name **`FAL_KEY`**. Get the key from https://fal.ai/dashboard/keys if you don't have it handy.
- [ ] **Never paste the key into the chat.** Put it only in the secrets setting.
- [ ] Remind Claude of your preference: *"Use ChatGPT's image model through fal (gpt-image-1.5, medium quality), keep it cheap."* (It's also written in HANDOFF.md.)

## 5. Putting the game online (when you're ready)

- [ ] Ask Playbot's Claude: *"How do I share a playable link of Boing from Playbot?"* Playbot may have its own way.
- [ ] Otherwise, the plan was playco.dev: `https://slam-bounce.playco.dev`. Ask Rishav or Chris Wu how to install Playco's `playco-web` tool. The link is public to anyone who has it.

## 6. Things you were still deciding

Pick these up whenever you like. Each is a toggle under **Feel** (hold the level name for 1 second to show the dev buttons):

- Boss stomps: 3 in a row (combo) or one per rest (rounds).
- Stars rule: few slams / 3 goals / coins buy back slams.
- Your own Spine Puffbelly; airships instead of balloons; the coin-bought fly powerup; first-start popup; more bonus rooms like the Elevator.
