# Troubleshooting

## Why browser-only
This workflow is a prompt package, not software. Agents that try to run commands, scripts or tests in a sandbox crash their browser runtime. The only tool needed is the browser, and the AI makes everything inside the VideoExpress web app.

## How to run it so this never happens
Use a chat that can operate a browser, give it the system prompt from `SYSTEM_PROMPT.md`, and answer the six intake questions.

### ChatGPT desktop app, built-in browser (recommended for ChatGPT)
Mac or Windows. Settings → General → Permissions → **Full access**, then pick Full access in the chat's permissions menu. Pick **Work**, open the built-in browser, sign in to https://app.videoexpress.ai/, paste the prompt. Allow VideoExpress when asked.

### ChatGPT web or mobile, cloud browser
Pick **Work** where available and ask for its cloud browser. It has its own session: take over the browser to sign in to VideoExpress, then hand control back.

### ChatGPT Project
Add `SYSTEM_PROMPT.md` as a Project source and the short loader from `CHATGPT_SETUP.md` as the Project instructions. Start each video as a new chat in the Project.

### Codex
Open the repo in a session with browser control and say: `Follow SYSTEM_PROMPT.md and make my Christmas mini drama.` `AGENTS.md` loads automatically.

### Claude
Claude in Chrome, or the Claude desktop app's built-in browser. `CLAUDE.md` loads in Claude Code.

## Symptom → fix

### Setup and browser

| Symptom | Fix |
|---|---|
| "process launcher failed", "browser-control session exited" (ChatGPT) | Full access is off for this chat. Turn it on (Settings, then the chat's permissions menu), reply `done`; the AI continues from its last checkpoint. |
| ChatGPT sees the browser but clicks do nothing (Mac) | Allow Screen Recording and Accessibility for ChatGPT in System Settings → Privacy & Security, restart ChatGPT. |
| It seems to have forgotten a rule after a long session | Say: `Re-read the system prompt section for this stage and continue.` If the chat lost it, attach `SYSTEM_PROMPT.md` and say: `Read the attached file and continue from the checkpoint.` |
| It stops to ask you something | If it is a sign-in, verification, Terms, Disclaimer or platform confirmation, do that one action yourself and say: `Done. Continue from your last checkpoint.` |
| A session stopped partway | Paste the last checkpoint or resume block and say `Resume this production from the checkpoint.` It checks My AI Characters, My AI Videos, saved projects and My Videos before making anything again. |

### Your character

| Symptom | Fix |
|---|---|
| It can't find your photo | Upload it to Media Library → My Media → Images with the Media name `STAR - photo` and reply `done`. |
| The character doesn't look like you | It retries once per step and keeps the best. Use a clear, front-facing, well-lit photo with one face and no filter. |
| A Consistent Character **Disclaimer** appears | Take over, read it and click I Agree yourself if you agree, then hand control back. The AI never accepts it for you. |

### Shots

| Symptom | Fix |
|---|---|
| A different face in some shots | The wrong anchor was in a reference slot. Use Character fills the next empty slot, so the AI empties the slots first; ask it to redo that shot. |
| A close-up came out full-body | The close-up must use the chest-up character line plus "Framed from mid-chest up". Ask it to redo that picture. |
| Eyes look the wrong way | The eyeline must name both eyes and a target ("both eyes looking straight into the camera lens"). Ask it to redo that picture. |
| An extra person appears | The prompt needs "Exactly one person / two people in frame and no one else" and no crowds in the set; redo once. |
| The voice changes between shots | Voices are designed in words and can drift a little. The AI pastes the same voice line every time; ask it to redo a shot whose voice is clearly off. |
| Music or singing appears | Every prompt ends with "No music."; ask for that shot again. |
| Letters or a subtitle appear in a clip | The AI checks every dialogue clip and redoes one with burned-in text once. |
| "Please wait until your existing videos are generated…" | Nothing was created. The AI retries after 60 s, 2 min and 4 min; after four tries it marks the shot blocked and continues. |

### Edit and export

| Symptom | Fix |
|---|---|
| The clips have different names than the shot tags | Expected: VideoExpress renames clips after its own version of the prompt. The AI matches clips by the Video ID shown in Details. |
| Pauses or frozen frames between shots | Ask the AI to trim that clip again: in point at the first motion or word, out point right after the action or line. |
| A word is cut off | Ask the AI to move that clip's out point later. |
| Gaps between clips | Click **Auto Align Clips**. |
| The Delete key does nothing | Expected: right-click the clip → **Delete**. |
| The project looks different from what you saved | The editor keeps the last project loaded. The workflow clicks New and names the project in its first Save; if an older project was changed by mistake, reopen it from **Open**. |
| The export isn't in My Videos yet | It can take a few minutes; reopen **My Videos**. If a Progress box shows, close it (never Stop). |
| You wanted a download | The AI doesn't download. Use the download icon next to the video in **My Videos**. |
