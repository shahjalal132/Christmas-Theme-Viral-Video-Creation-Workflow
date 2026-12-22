# Christmas Theme Viral Video Creation Workflow: VideoExpress 4.0 (v4.0.0-rc2)

**Upload one photo, give a one-line story, and get back a fast-paced vertical (9:16) mini drama starring you, as a 3D cartoon character (or Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon or any look), with spoken dialogue, sound and no dead air.**

Your AI agent does all the work in [VideoExpress](https://app.videoexpress.ai/) in your own browser: it writes the script and shot list, turns your photo into a character in your style, saves each character so it stays the same in every shot, makes every start picture and clip with native voices and sound, places the clips in order, trims the dead air, saves the project under its own name and exports it. No GO round, no audits and no approval rounds for routine creative steps: one reply from you, one finished video back.

> **Status: release candidate (v4.0.0-rc2, 2026-12-22).** Rebuilt for VideoExpress 4.0 as one standalone system prompt in the VOX Style workflow's layout (same sections, rules, intake form, ledger, docs and skill folder). Tested once end to end ("The Shop-Bought Turkey", 30 s, 10 shots, 3D cartoon) on a pre-release VideoExpress 4.0: 10/10 shots with no retries, both characters consistent, no burned-in captions. The production server and the non-3D styles have not been checked yet. See [CHANGELOG.md](CHANGELOG.md).

## Quick start (3 minutes)

1. **Upload your photo** to VideoExpress: https://app.videoexpress.ai/ → **Media Library** → **My Media** → **Images** → **Upload file** → **+ Add files**, Media name `STAR - photo` → **Upload files**. One clear, front-facing, head-and-shoulders photo of you (or of an adult who agreed). No children, celebrities or public figures.
2. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. The prompt's first message walks you through this.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to VideoExpress there.
   - **ChatGPT Project:** add [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) as a Project source.
   - **Codex with browser control:** open this repo and ask it to follow SYSTEM_PROMPT.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
3. **Paste the system prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It is one standalone prompt with every instruction; nothing else needs to be loaded.
4. **Answer the six questions** (or fill in the lines at the end of the prompt):

   | Question | Default |
   |---|---|
   | Photo | uploaded as `STAR - photo` (or "no photo": the agent invents the star) |
   | Story | one or two sentences, "surprise me", or "give me ideas" |
   | Style | 3D cartoon |
   | Theme | Christmas |
   | Co-star | none (a second adult photo, `COSTAR - photo`) |
   | Length | 45 s (30–90 s) |

5. **Wait.** The agent posts a 4-line production card, short checkpoints along the way so a stopped session can be resumed, and ends with the real status. The video waits in **My Videos**; the agent does not download it.

The agent comes back to you only when VideoExpress needs you to sign in, shows a Terms or Disclaimer screen, asks you to top up credits, or when your photo is missing. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms or disclaimers, buys credits, upgrades, changes billing or turns on public sharing for you.

## How it works

| Stage | What the agent does |
|---|---|
| Plan | A fast story (hook, want, escalation, low point, twist, heart beat, payoff, button) cut into length ÷ 3 shots, about 40 % silent; each character written down once as four fixed texts (full look, chest-up look, short tag, voice) |
| Your character | **Stylize Character** turns your photo into your style; a chest-up **anchor** in the drama's outfit is made from it and saved with **Save character** |
| Shots | **Create Video From Prompt**, per shot: the characters through **Use Character**, one start picture with **Create Image**, then **Create Video** with the dialogue and sound written into the prompt (5 s for a line, 4 s silent) |
| Edit | **New** project, Vertical 9:16, every clip by **Add to Timeline** in story order, each clip trimmed to where the action and words are, gaps closed with **Auto Align Clips** |
| Deliver | Saved as `[Title] – Mini Drama`, exported High / FullHD / mp4, listed in **My Videos** |

## What's in this repo

| File | Purpose |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | The whole workflow: paste everything below the line |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | Full access and the browser routes in ChatGPT |
| [examples/the-shop-bought-turkey.md](examples/the-shop-bought-turkey.md) | The tested production: characters, shot list, trims |
| [docs/community-entry.md](docs/community-entry.md) | Text for the DualUp community page |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it, symptom → fix |
| [skills/christmas-mini-dramas-workflow/](skills/christmas-mini-dramas-workflow/SKILL.md) | Skill summary with references: UI map, characters and prompts, shots and trim |
| [CHANGELOG.md](CHANGELOG.md) | What changed for VideoExpress 4.0 |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | File tree and upload steps |
| [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | Short rules for coding agents that open this repo |

## Safety and fair use

Only your own photo or an adult who agreed; never children, celebrities or public figures. Every other character is invented. Voices are designed in words, never cloned. Stories are original and family-friendly. **Share this in the public gallery** stays off.
