## Install guide

Setup takes about 20 minutes for the first tool, and about 5 for each one after. In each tool you do three things, in this order:

1. **Connect your files**, so the tool can reach your playbook and your ADs.
2. **Give it your playbook**, so it knows your folders and your rules.
3. **Give it the skill**, so it knows how to keep an AD.

Start with one tool. Get one AD working end to end, then add the next tool.

### Before you start

**1. Pick where ADs will live.**

- **Mode A (Google Docs):** pick or create a Drive folder to be your root folder, for example "Work". Each task gets its own dated folder inside it. This is the mode the skill is built and tested on.
- **Mode B (Markdown files):** pick a folder your tools can reach. That can be a local or git folder that a coding agent works in, or a synced folder in SharePoint, OneDrive, Dropbox or iCloud. Each AD is a plain `.md` file.

On Microsoft 365, use Mode B: keep ADs as `.md` files in SharePoint or OneDrive. The skill doesn't edit Word documents in place, so Word files don't work as ADs yet. Your playbook can still be a Word doc (see step 3).

**2. Fill in the playbook once.** Copy [ai-playbook-template.md](../alignment-docs/templates/ai-playbook-template.md) and fill in every `<placeholder>`. At minimum, set the root folder, the storage mode, the writing style and your signer name. These settings live in the playbook, not in `SKILL.md`, so a skill update never wipes them.

**3. Decide how tools get the playbook.** There are two ways. You can mix them across tools.

- **Keep it in a doc, and point to it (recommended).** Save the playbook as a Google Doc in Drive, or a Word doc in SharePoint or OneDrive. Then paste this short pointer into each tool's custom instructions:

  > Before any task, read my AI playbook: `<link to the playbook doc>`. If it disagrees with these instructions or your memory, the playbook wins.

  Why this is better: you change one doc, and every tool reads the latest version the next time it starts. It also fits tools with short instruction limits. For example, ChatGPT's custom instructions hold 1,500 characters on the free plan. It needs the file connector from step 4, because the tool has to open the doc.

- **Paste it in.** Paste the whole playbook into each tool's custom instructions. This works with no connector. But each time you change the playbook, you have to paste it again in every tool, and the copies drift apart if you forget one.

**4. Connect your files.** Turn on the file connector in each tool, so it can reach your playbook doc and your AD folder:

- **Google Drive** connector, for Google Docs (Mode A) and for a playbook kept in Drive.
- **SharePoint / OneDrive (Microsoft 365)** connector, for Microsoft files.

Then check what the connector can do:

- **To read the playbook,** read access is enough.
- **To keep ADs,** the tool must be able to *edit* files, not only read or search them. Many connectors can only read, and some can only create new files. With a connector that can't edit, every update becomes a new copy, and the AD stops being one story. If yours can't edit, use a tool that can for AD work, or use Mode B in a folder the tool can write to.

A coding agent working in a local folder (Mode B) needs no connector.

**Where custom instructions live.** Menus move often. If these don't match what you see, check the tool's help pages.

| Tool | Where to paste the pointer or the playbook |
|---|---|
| Claude | Settings > Your Claude > Instructions (older layouts call it "Instructions for Claude"). For one Project only: the Project's instructions. |
| ChatGPT | Settings > Personalization > Custom instructions (in the mobile app: Settings > Customize ChatGPT). For one Project or custom GPT: its instructions. |
| Gemini | Settings & help > Personal Intelligence > Instructions for Gemini (older layouts call it "Saved info"). For one Gem: the Gem's instructions. |
| Claude Code | `~/.claude/CLAUDE.md` for all projects, or the project's `CLAUDE.md`. |
| Codex, Cursor, other agents | `AGENTS.md`, a rules file, or the system prompt. |

### Claude (claude.ai and the desktop app)

1. **Files:** turn on the Google Drive connector, or the Microsoft 365 connector for SharePoint and OneDrive.
2. **Playbook:** paste the pointer (or the whole playbook) into Settings > Your Claude > Instructions. That applies to every chat. To use it in one Project only, put it in that Project's instructions.
3. **Skill:** zip the `alignment-docs` folder (the folder itself, with `SKILL.md` at its top level), and upload the zip as a custom skill in Claude's skills settings.
   - Alternative: create a Project and paste `SKILL.md` into its instructions.
4. **Test:** in a new chat, send the start prompt from the README with a small task.

### Claude Code

1. **Files:** Mode B works out of the box in the project folder. For Mode A, add a Google Drive or Google Docs MCP server that can edit Docs.
2. **Playbook:** paste the pointer (or the whole playbook) into `~/.claude/CLAUDE.md` for all projects, or into the project's `CLAUDE.md`.
3. **Skill:** copy the folder to `~/.claude/skills/alignment-docs/` for all projects, or to `.claude/skills/alignment-docs/` inside one project.
4. **Test:** run `claude` and send the start prompt.

### ChatGPT

`SKILL.md` is about 20,000 characters, which is too long for ChatGPT's custom instructions or a custom GPT's instructions. Upload it as a file instead.

1. **Files:** connect Google Drive, or SharePoint and OneDrive. Confirm the connector can edit files, not only read them, before you rely on it for ADs.
2. **Playbook:** paste the pointer into Settings > Personalization > Custom instructions. The pointer is short, so it fits the free plan's 1,500-character limit. If you paste the whole playbook instead, check that it fits.
3. **Skill:** create a Project (or a custom GPT) and upload `SKILL.md` as a file. Add this line to the Project's (or GPT's) instructions: "Follow the alignment-docs rules in the uploaded SKILL.md file."
4. **Test:** start a chat in that Project and send the start prompt.

### Codex

1. **Files:** Mode B works in the working folder. For Mode A, connect Google Drive with edit access.
2. **Playbook:** add the pointer (or the whole playbook) to the `AGENTS.md` of your repo or working folder.
3. **Skill:** add the contents of `SKILL.md` to the same `AGENTS.md`, below the playbook, or install the folder in Codex's local skills folder (commonly `~/.codex/skills/`). Codex's setup changes often, so check its current docs for the exact folder.
4. **Test:** send the start prompt.

### Gemini

1. **Files:** connect Google Drive. Gemini can reach Drive in many accounts, but confirm that it can edit a Doc in place before you rely on Mode A.
2. **Playbook:** paste the pointer (or the whole playbook) into Settings & help > Personal Intelligence > Instructions for Gemini, or into a Gem's instructions.
3. **Skill:** create a Gem, upload `SKILL.md` as a knowledge file, and add the line "Follow the alignment-docs rules in the uploaded SKILL.md file." to the Gem's instructions.
4. **Test:** open the Gem and send the start prompt.

### Any other tool (Cursor, local models, agents you build)

1. **Files:** give the tool file access: a Drive or SharePoint connector or MCP server, or a working folder for Mode B.
2. **Playbook:** put the pointer (or the whole playbook) wherever the tool keeps standing instructions: a system prompt, a rules file, or an `AGENTS.md`.
3. **Skill:** put `SKILL.md` in the same place. If there's a length limit, give the tool the file and a one-line pointer to it.
4. **Test:** send the start prompt.

### Updating to a new version

1. Read the [changelog](../alignment-docs/CHANGELOG.md) for anything you need to move.
2. Replace the skill in each tool. Your settings are in your playbook, so you don't need to fill anything in again.

Tip: the playbook-in-a-doc idea works for the skill too. Keep `SKILL.md` in the same folder as your playbook doc, and add one line to the playbook: "Before you use the alignment-docs skill, read the latest SKILL.md from `<folder>`." Then you update one file instead of every tool. This only works in tools that can read that folder.
