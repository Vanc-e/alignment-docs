# Alignment docs

A skill that teaches an AI tool two things: how to read your settings, and how to keep a running, cold-handoff record of a piece of work.

## What it is

Two parts:

1. **An AI playbook** placed in every tool's system instructions: who you are, where your files live, how they are organized, where your skills are, and what is and is not allowed without your OK. Your settings for this skill live here too.
2. **One alignment doc (AD) per task**: Goal, Initial state, Target state, Current state, and Path (the steps and decisions so far). The AD is the handoff any AI tool or person can pick up cold.

Tool agnostic: any model, any provider, even a local model, because the memory lives in files, not in the chat. The one requirement: the tool must be able to read and edit your files. For Google Docs, that means a Google Drive or Docs connector. For plain `.md` files, it means access to the folder.

## The 5-minute idea

Second brains (Obsidian, Notion, a custom notes app) need too much upkeep: another app to maintain, another sync to keep working, another skill to keep in step across every tool you use. This skill strips that down. The files you already use for the work (Google Docs, or plain `.md` files in a folder you already sync) become the memory. One AD per task is the map: it says what the task is for, where it started, what done looks like, where it stands now, and every decision made along the way. Any tool, in any chat, reads the AD first and picks the work up as if it had been there the whole time.

## Setup

1. **Connect your files.** Turn on your tool's file connector: Google Drive for Google Docs, or SharePoint / OneDrive (Microsoft 365) for Microsoft files. The tool needs it to read your playbook and to keep ADs. For ADs, check that it can edit files, not only read them. A coding agent in a local folder needs no connector.
2. **Set up the playbook.** Copy `templates/ai-playbook-template.md` and fill in every `<placeholder>`. Your folders, storage mode, writing style and signer name go here, not in `SKILL.md`, so you can update the skill without losing them. Then give it to each tool in one of two ways:
   - **Keep it in a doc (recommended).** Save it as a Google Doc or a Word doc the tool can reach, and paste this pointer into the tool's custom instructions: "Before any task, read my AI playbook: `<link to the playbook doc>`. If it disagrees with these instructions or your memory, the playbook wins." You change one doc, and every tool reads the latest version.
   - **Paste it in.** Paste the whole playbook into each tool's custom instructions. This needs no connector, but you update every tool by hand.

   Custom instructions are in Claude under Settings > Your Claude > Instructions, in ChatGPT under Settings > Personalization > Custom instructions, and in Gemini under Settings & help > Personal Intelligence > Instructions for Gemini. Menus move; see the repo's `docs/install.md` for other tools.
3. **Install the skill** in each tool (see below).
4. **Start a task** with the start prompt.

## Install

| Tool | Steps |
|---|---|
| **Claude** (claude.ai) | Zip this `alignment-docs` folder and upload it as a custom skill, or paste `SKILL.md` into a Project's instructions. |
| **Claude Code** | Copy this folder to `~/.claude/skills/alignment-docs/` for all projects, or to `.claude/skills/` inside one project. |
| **ChatGPT** | Upload `SKILL.md` as a file to a Project or a custom GPT, and add one line to its instructions: "Follow the alignment-docs rules in SKILL.md." The full file is too long to paste into custom instructions. |
| **Codex** | Put `SKILL.md`'s contents in `AGENTS.md`, or in Codex's local skills folder (commonly `~/.codex/skills/`). Codex's setup steps change; check its current docs for the exact folder name. |
| **Other tools** | Paste `SKILL.md` into the system prompt, or wherever that tool keeps standing instructions. If that field has a length limit, upload the file and point to it instead. |

## Start prompt

Use this to kick off a new task:

> Use the alignment-docs skill: pitch me a plan for `<task>` with Goal, Initial state, Target state, Current state and Path, and wait for my OK before you file it. Read related context here to form your understanding: `<links, files, folders, or pasted notes>`.

The last sentence is optional. Point the tool at what you already have (meeting notes, a brief, an email thread, a folder, or a pasted chat), so the plan starts from your context. The AD lists those sources, so the next tool reads them too.

## Pick up prompt

Use this when you switch tools partway through a task:

> Use the alignment-docs skill: read `<path or link to the AD>` and pick up the work from its Current state.

Or just ask, in plain words:

> Where are we on `<work title or workstream>`? What decisions are needed from me?

The tool finds the AD by its title in your root folder, and answers with the status, the next step, and every decision that waits on you.

## What's in this folder

- `SKILL.md` - the skill itself. Load this into your tool.
- `README.md` - this file.
- `templates/ai-playbook-template.md` - a short playbook to paste into every tool's system instructions. Your settings go here.
- `templates/alignment-doc-template.md` - a blank AD to copy for a new task.
- `examples/website-redesign-alignment.md` - a fully synthetic worked example of a filled-in AD.
- `LICENSE`, `CHANGELOG.md`, `VERSION`.

## Storage modes

| | Mode A: Google Docs | Mode B: Markdown-only |
|---|---|---|
| Needs | A Google Drive/Docs connector or API | Nothing extra; any tool that reads and writes text files |
| Where an AD lives | A Google Doc in Drive | A `.md` file in a local, synced (Dropbox, iCloud, work sync), or git-tracked folder |
| File/Doc name | `<slug>-alignment` | `<slug>-alignment.md` |
| Folder | A Drive folder per task | `YYYY-MM-DD-slug/` |
| Editing | Google Docs API (named ranges, with a heading-based fallback) | Edit the file in place, by its Markdown heading |

See `SKILL.md`'s "Storage modes" section for the full rules. Everything else in the skill works the same in both modes.

## Obsidian

ADs link to each other as `[[exact-title]]` and tag topics as `#topic`, the way Obsidian writes them. In Mode B, the file name matches the title, so you can open your root folder as an Obsidian vault and the links and tags work as they are. Mode A users who want the same need their own export of the Google Docs to `.md` files; this release does not include one.

## License and version

MIT License (see `LICENSE`). Current version: 2.0.0 (see `VERSION` and `CHANGELOG.md`).
