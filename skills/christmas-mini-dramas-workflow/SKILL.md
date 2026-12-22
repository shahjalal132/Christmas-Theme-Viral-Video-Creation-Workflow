---
name: christmas-mini-dramas-workflow
description: Christmas Mini Drama Producer (v4.0.0-rc2). Turn the user's photo into a character in their chosen style (3D cartoon by default) and make a fast-paced 9:16 mini drama starring them end to end in the VideoExpress 4.0 web app with a browser: story and shot list, Stylize Character, chest-up anchors saved with Save character, one start picture per shot with Use Character references, clips with native dialogue and sound, Add to Timeline, a trim of every clip to its action and line, and an export. Use when the user asks for a Christmas (or other themed) mini drama, short drama or viral vertical video starring their photo in VideoExpress.
---

# Christmas Mini Drama Producer in VideoExpress 4.0

The full recipe is `../../SYSTEM_PROMPT.md` at the repository root (everything below its line). Follow it exactly. Its instructions end with the marker `END OF SYSTEM PROMPT — Christmas Mini Drama Producer — v4.0.0-rc2 — Sections 0–9 complete.`

## The flow
1. **Intake** (one message, six questions, system prompt Section 1): photo uploaded as `STAR - photo` (or "no photo"), story (or "surprise me", "give me ideas"), style (default 3D cartoon), theme (default Christmas), co-star (default none), length (default 45 s, 30–90).
2. **Plan once** (Section 2): five story lines, N = length ÷ 3 shots (about 40 % silent, twist at S(round(N × 0.7))), four fixed texts per character (Bible line, UPPER line, Short Tag, VOICE line), production record and ledger. Post the 4-line production card and start.
3. **Characters first** (Section 4): Stylize Character → chest-up anchor in Create Video From Prompt → **Save character** `[NAME] - anchor` (+ Save Image as fallback). Invented characters the same, without a reference.
4. **Lengths** (Section 5): 5 s dialogue, 4 s silent (real 5.17 / 4.45 s); trim targets 2.5–3.5 s.
5. **Shots** (Section 6): one dialog for all shots; per shot: settings, references with **Use Character** (fills the next empty slot), image prompt, image enhancer unticked, **Create Image** (one picture), 2-second check, video prompt, Advanced Mode (video enhancer off, Video Only OFF, length 5/4), **Create Video** once, record the **Video ID**.
6. **Check** (6c): match clips by **Details** ID, burned-in text check on dialogue clips, note each line's start and end.
7. **Assemble** (Section 7): New → Vertical 9:16 → Add to Timeline in order → Auto Align → first Save names the project → trim each clip to its action and line (edge drag at measured px/s) → Auto Align → Save → Export Video.
8. **Deliver** (Section 8) with the real status. Checkpoints after the characters, every five shots and after the last.

## Non-negotiables
1. **Browser for production.** Work at https://app.videoexpress.ai/. You may read the system prompt, examples and checkpoints pasted or attached in the chat, stored in the Project, or present in the repository. Run no shell commands, scripts, installs or tests, call no backend services, generate nothing locally and read no unrelated personal files.
2. **No preflight, and confirmations only where required.** No capability audit, readiness check, model verification or cost estimate. Routine creative and production steps need no approval. Respect any confirmation, security or takeover request from your platform or VideoExpress. Never accept legal terms or the Consistent Character Disclaimer, buy credits, upgrade, change billing or enable public sharing. Never enter an API key, password or code. Never name the generation models or expose internal routes, templates or settings.
3. **Consent and likeness.** Only the user's own photo or a consenting adult's; never a child, celebrity or public figure. Every other character invented. Voices designed in words, never cloned.
4. **Never overwrite a project.** New, then the first Save names it. **Share this in the public gallery** OFF everywhere. Never download the export.
5. **Paste, never paraphrase** the four fixed texts. UPPER line + "Framed from mid-chest up, legs and feet out of frame." on close-ups; the full line on medium and wide. Eyeline in full ("both eyes looking straight into the camera lens"). "Exactly … in frame and no one else."
6. **Untick the image enhancer after every edit of the Image Prompt** (typing re-ticks it).
7. **Video prompt form.** Shot tag; STYLE TAG SHORT + THEME CUE; motion from frame 1; Short Tags; one quoted line of 4–8 words "after one quick breath" in the full VOICE line with one delivery tag; Sound line; "No music. No subtitles. No on-screen text."; at most 180 words.
8. **Match clips by Video ID** (Details), never by title: the app rewrites the prompt and the card title.
9. **Trim to the line**, never a fixed amount on dialogue clips: lines start 0.3–2.3 s in. Never cut into a word.
10. **Retries.** Regenerate a picture or clip once for a clear failure only. "Please wait…": retry after 60 s, 2 min, 4 min; stop after four tries. Check My AI Videos before resubmitting an unclear submission.
11. **Failures are reported honestly.** Submission-complete, edit-ready, delivered. Report only what you saw.

## Only stop for
An out-of-credits screen, a missing photo (ask once), or a confirmation, security or takeover request. For sign-in, verification, a Terms screen or the Disclaimer, ask the user to take over and hand control back. Never ask for passwords or codes in chat. Then continue from the checkpoint.

## Live verification
Checked in a full run on a pre-release VideoExpress 4.0 server on 2026-12-22 (The Shop-Bought Turkey, 30 s, 10 shots, 3D cartoon; exported 31.6 s, 1080×1920, 0 retries). Not yet verified: the production server, Realistic and the other styles, a real photo, an animal sidekick, lengths above 30 s, the out-of-credits path.

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk used by this workflow
- `references/characters-look-and-prompts.md`: the cast, the four fixed texts, the look and the prompt forms
- `references/shots-trim-and-timeline.md`: shot lengths, clip matching, trimming and export
- `../../examples/the-shop-bought-turkey.md`: a complete tested production
