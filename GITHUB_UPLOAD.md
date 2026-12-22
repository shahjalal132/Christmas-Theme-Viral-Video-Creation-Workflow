# Putting v4.0.0-rc2 on GitHub

Repo: https://github.com/shahjalal132/Christmas-Theme-Viral-Video-Creation-Workflow

This is the **Christmas Theme Viral Video Creation Workflow** (Christmas Mini Drama Producer) v4.0.0-rc2: a release candidate for VideoExpress 4.0, tested on a pre-release server only. It replaces the earlier playbook-loader workflow (v2.1.0).

`SYSTEM_PROMPT.md` is the whole workflow: everything below its line is pasted into a chat or onto the community page, and it loads nothing else. Edit that one file to change the workflow.

## (a) The repo: file tree

```
Christmas-Theme-Viral-Video-Creation-Workflow/
├── README.md               ← start here (what it does, quick start)
├── SYSTEM_PROMPT.md        ← the whole workflow, one standalone prompt (ends with the END OF SYSTEM PROMPT line)
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, Project loader, where each prompt goes
├── AGENTS.md               ← tells Codex: read the instructions, run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: read the instructions, run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keeps media files out of the repo
├── assets/
│   └── thumbnail/          ← 1200×630 png (and optional animated gif/mp4) to be added
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   └── troubleshooting.md  ← how to run it + symptom → fix
├── examples/
│   ├── README.md
│   └── the-shop-bought-turkey.md
└── skills/
    └── christmas-mini-dramas-workflow/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md
            ├── characters-look-and-prompts.md
            └── shots-trim-and-timeline.md
```

## (b) Upload steps

1. Review the diff against the current `main`.
2. Copy the files above into the repo, commit with a message that names the version (for example `v4.0.0-rc2: ...`) and push to `main`.
3. Test the system prompt in a fresh chat on a pre-release server (or production once verified).
4. Add the thumbnail under `assets/thumbnail/` and fill the community page from `docs/community-entry.md`.
