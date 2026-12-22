# Changelog

## v4.0.0-rc2 (2026-12-22): VOX Style layout

- `SYSTEM_PROMPT.md` reorganised into the VOX Style workflow's sections: 0 rules (16, with consent and family-friendly rules folded in), 1 intake as six questions asked together with defaults, 2 plan (2a story and shot list with premises, 2b cast and the four fixed texts, 2c record, ledger, checkpoint, resume and production card), 3 the look (style row, theme kit, image prompt order, content guards, settings), 4 characters made once and reused, 5 shot lengths and trim plan, 6 one dialog shot by shot (per-shot steps, clip check, video prompt form, worked example), 7 assemble, trim and export, 8 delivery, 9 symptom table. Shorter (65 KB, was 80 KB) with the same rules and templates.
- Added the VOX package files: `docs/community-entry.md`, `docs/troubleshooting.md`, `examples/README.md`, `GITHUB_UPLOAD.md`, and `skills/christmas-mini-dramas-workflow/` with `SKILL.md` and three references (UI map, characters and prompts, shots and trim).
- Clip playback is allowed only to find each line's start and end and to check for burned-in captions; the rest of the run uses status, details and thumbnails.

## v4.0.0-rc1 (2026-12-22): VideoExpress 4.0

Rebuilt from the community Christmas Mini Dramas workflow (v2.1.0) for VideoExpress 4.0, and tested once end to end ("The Shop-Bought Turkey", 30 s, 10 shots, 3D cartoon) on a pre-release VideoExpress 4.0.

### Packaging
- One standalone `SYSTEM_PROMPT.md` with every instruction (Sections 0–9). No playbook to load, no part files, no links to fetch.
- Same layout and rules as the other 4.0 workflows: no GO round or approval rounds, no preflight, terms and disclaimers always left to the user, never overwrite a project, rule 16 "keep going until the video is delivered".

### VideoExpress 4.0 changes
- **Create Image returns one picture.** It becomes the centred, active slide; no more "pick the better of two".
- **Save character / Use Character.** Anchors are saved to **My AI Characters** by name and added to shots with **Use Character**, which fills the next empty reference slot (empty the slots first to change slot 1). The **My AI Images** copy stays as a fallback.
- **Image enhancer re-ticks itself** whenever the Image Prompt is typed into: it is unticked after typing, every shot.
- **Eyeline written out** in every start picture: "both eyes looking straight into the camera lens" (shorter wordings were ignored) or "both eyes looking at NAME / fixed on the prop".
- **Clips matched by Video ID.** The app rewrites the video prompt and titles finished clips with the rewrite, so the `S## —` tag no longer identifies them. The dialog's "Video: <id>" is recorded per shot and checked against the card's **Details**.
- **Refusal wording** for too many videos at once is generic ("please wait…" or "up to … in parallel"); in the test, ten clips submitted about 1.5 minutes apart were all accepted.
- **Add to Timeline** (library right-click) replaces dragging clips onto the timeline.
- **Real clip lengths** (4 → about 4.45 s, 5 → about 5.17 s) used for the trim maths.
- **Dead-air trim** now finds where each line really starts and ends: spoken lines started anywhere from 0.3 to 2.3 s into a clip. The blind fallback trims dialogue clips only slightly, because v2.1.0's "cut the last second" would have cut words.
- **New** project, Vertical 9:16 clicked after New, project named in the first-Save dialog.
- Delivery points to **My Videos**; the agent no longer downloads.

### Kept from v2.1.0
Story structure and shot maths, the four fixed texts per character, voice design rules, style table, theme kits and premises, prompt templates, burned-in caption QC, consent and family-friendly rules, checkpoints and resume.

### Not tested yet
The production server, Realistic and the other non-3D styles, a real photo, an animal sidekick, lengths above 30 s, the out-of-credits path.
