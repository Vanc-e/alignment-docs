## Install guide

Setup takes about 20 minutes for the first tool, and about 5 for each one after. You do three things in each tool: give it the playbook, give it the skill, and make sure it can reach your files.

Start with one tool. Get one AD working end to end, then add the next tool.

### Before you start

**1. Pick where ADs will live.**

- **Mode A (Google Docs):** pick or create a Drive folder to be your root folder, for example "Work". Each task gets its own dated folder inside it.
- **Mode B (Markdown files):** pick a folder your tools can reach, for example a synced folder or a git repo.

**2. Fill in the playbook once.** Copy [ai-playbook-template.md](../alignment-docs/templates/ai-playbook-template.md) and fill in every `<placeholder>`. At minimum, set the root folder, the storage mode, and the writing style. You'll paste the same text into every tool, so keep it in one place (a Google Doc works well) and copy from there.

**3. Check file access.** The tool must be able to *edit* files, not only read them:

- **Mode A:** the tool needs a Google Drive or Google Docs connector that can edit a Doc in place. Some connectors can only read files or create new ones. With those, every update becomes a new copy, and the AD stops being one story. If yours can't edit, use Mode B in that tool.
- **Mode B:** the tool needs access to the folder, for example a coding agent running in that folder.

Menu names change often, so the steps below describe what to do, not where every button is. If a step doesn't match what you see, check the tool's own docs.

### Claude (claude.ai and the desktop app)

1. **Skill:** zip the `alignment-docs` folder (the folder itself, with `SKILL.md` at its top level). Upload the zip as a custom skill in Claude's skills settings.
   - Alternative: create a Project and paste `SKILL.md` into its instructions.
2. **Playbook:** paste your playbook into your personal instructions (applies to every chat), or into a Project's instructions (applies to that Project only).
3. **Files:** connect Google Drive for Mode A.
4. **Test:** in a new chat, send the start prompt from the README with a small task.

### Claude Code

1. **Skill:** copy the folder to `~/.claude/skills/alignment-docs/` for all projects, or to `.claude/skills/alignment-docs/` inside one project.
2. **Playbook:** paste it into `~/.claude/CLAUDE.md` for all projects, or into the project's `CLAUDE.md`.
3. **Files:** Mode B works out of the box in the project folder. For Mode A, add a Google Drive or Docs MCP server that can edit Docs.
4. **Test:** run `claude` and send the start prompt.

### ChatGPT

`SKILL.md` is about 20,000 characters, which is too long to paste into ChatGPT's custom instructions or a custom GPT's instructions. Upload it as a file instead.

1. **Skill:** create a Project (or a custom GPT) and upload `SKILL.md` as a file.
2. **Playbook:** paste your playbook into the Project's (or GPT's) instructions, and add this line at the top: "Follow the alignment-docs rules in the uploaded SKILL.md file."
   - If your playbook is too long for the instructions field, upload it as a second file and point to it the same way.
3. **Files:** connect Google Drive for Mode A, and confirm it can edit Docs, not only read them.
4. **Test:** start a chat in that Project and send the start prompt.

### Codex

1. **Skill:** put the contents of `SKILL.md` in the `AGENTS.md` of your repo or working folder, or install the folder in Codex's local skills folder (commonly `~/.codex/skills/`). Codex's setup changes often, so check its current docs for the exact folder.
2. **Playbook:** add it to the same `AGENTS.md`, above the skill.
3. **Files:** Mode B works in the working folder. For Mode A, connect Google Drive with edit access.
4. **Test:** send the start prompt.

### Gemini

1. **Skill:** create a Gem and upload `SKILL.md` as a knowledge file.
2. **Playbook:** paste your playbook into the Gem's instructions, and add the line "Follow the alignment-docs rules in the uploaded SKILL.md file."
3. **Files:** Gemini can reach Google Drive in many accounts. Confirm that it can edit a Doc in place before you rely on Mode A.
4. **Test:** open the Gem and send the start prompt.

### Any other tool (Cursor, local models, agents you build)

1. Put the playbook and `SKILL.md` wherever the tool keeps standing instructions (a system prompt, a rules file, or an `AGENTS.md`). If there's a length limit, give the tool the file and a one-line pointer to it.
2. Give the tool file access: a Drive connector or MCP server for Mode A, or a working folder for Mode B.
3. Send the start prompt.

### Updating to a new version

1. Read the [changelog](../alignment-docs/CHANGELOG.md) for anything you need to move.
2. Replace the skill in each tool. Your settings are in your playbook, so you don't need to fill anything in again.

Tip: in Mode A, you can keep `SKILL.md` in a Drive folder and add one line to your playbook: "Before you use the alignment-docs skill, read the latest SKILL.md from `<Drive folder>`." Then you update one file instead of every tool. This only works in tools that can read your Drive.
