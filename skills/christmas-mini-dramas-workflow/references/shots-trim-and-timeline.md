# Shots, trim and timeline

A summary of system prompt Sections 5–7. The system prompt is the source of truth.

## Shot lengths
| Shot | Requested | Real | Target after trim |
|---|---|---|---|
| Dialogue | 5 s | about 5.17 s | 2.5–3.5 s (hook, heart beat, last shot up to 4 s) |
| Silent | 4 s | about 4.45 s | 2.5–3.5 s |
N = length ÷ 3 shots; floor 1.5 s per clip.

## Finding the clips
- Record "Video: <id>" from the dialog after every Create Video.
- Finished cards are titled with the app's rewritten prompt, not your shot tag. Right-click → **Details** → the ID at the bottom identifies the clip. Within one production the cards (Newest) run S[N] … S01, each thumbnail its start picture.

## Where the words are (tested)
In the test, dialogue lines started 0.3–2.3 s into their clips (sound effects first) and ended 2.9–4.9 s in; silent clips settled into silence after 2.5–4 s. A fixed "cut the last second" would have cut words in two of five dialogue clips. So each clip's in and out points come from playing it once (Section 6c) and are written into the ledger.

| Kind | In point | Out point |
|---|---|---|
| Dialogue | 0.1 s before the first word (or the first real motion, if earlier) | 0.15 s after the last word |
| Silent | where the motion starts | the instant the action lands |

Blind fallback (cannot play media): silent clips −0.5 s at the start and −0.9 s at the end; dialogue clips −0.2 s at each end only.

## Timeline steps
1. Close the shot dialog, **New**, **Vertical 9:16**.
2. Right-click each clip in story order → **Add to Timeline** (appends to track 1). Check the rightmost clip after each.
3. **Auto Align Clips**, then **Save** (the first Save names the project `[Title] – Mini Drama`).
4. Zoom in two or three times; P = clip width ÷ real length.
5. Per clip: drag the right edge left by (real length − out) × P, the left edge right by in × P; re-read the width.
6. **Auto Align Clips**, check no gaps and the total, **Save**.
7. **Export Video** (High / FullHD / mp4) → **Create** → listed in **My Videos**. Never Stop a Progress box; never download.
