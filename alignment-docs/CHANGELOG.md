# Changelog

## 2.0.0 - 2026-12-03

Settings move out of the skill, so updates no longer overwrite them.

- Settings: the "Your settings" block is gone from `SKILL.md`. The skill reads its settings from your AI playbook, and asks if one is missing. If you filled in the old block, move those values to your playbook.
- Google Docs (Mode A): named range names are not unique, so a replace by name could wipe another section. The skill now deletes old ranges of the same name before it makes one, and replaces by range ID where it can.
- Google Docs (Mode A): a Path step added after a real list item no longer inherits its bullet. New ADs made from Markdown now keep step numbers and typed list items as plain text.
- Current state is signed once, at the end of the section, not on every paragraph.
- Removed `scripts/export-ads-to-md.gs`. A nightly export is an extension, not part of the skill. The README explains how Mode B works as an Obsidian vault.
- README: setup steps, an install fix for ChatGPT (the file is too long to paste into custom instructions), and the tool requirement stated up front.
- The skill description now also mentions tickets, handoffs, and switching tools.
- Setup: the README and install guide now start with connecting your files (Google Drive, or SharePoint / OneDrive), and explain two ways to give tools the playbook: a doc plus a short pointer in custom instructions (recommended), or pasting it in. They say where custom instructions live in Claude, ChatGPT and Gemini. On Microsoft 365, ADs are `.md` files (Mode B).
- Status questions: the skill now answers plain questions like "Where are we on X? What decisions are needed from me?" by finding the AD and reporting the status, the next step and the open decisions. The playbook template and the docs show this prompt.
- Starting an AD: the start prompt now points the tool at your context (links, files, folders, pasted notes). The skill reads that context first, lists it under "How to pick this up", and writes facts that exist only in pasted text into the AD.
- The example AD follows the signing rule.

## 1.0.1 - 2026-12-03

- Renamed the skill from `file-an-alignment-doc` to `alignment-docs`. The rules, templates, and example are unchanged. Install paths and start prompts now use the new name.

## 1.0.0 - 2026-12-03

First public release.

- `SKILL.md`: the skill, tool-agnostic, with Markdown-only and Google Docs storage modes.
- `README.md`: what it is, the 5-minute idea, and install steps for Claude, Claude Code, ChatGPT, Codex, and other tools.
- `templates/alignment-doc-template.md`: a blank alignment doc (AD) template.
- `templates/ai-playbook-template.md`: a short AI playbook template for system instructions.
- `examples/website-redesign-alignment.md`: a fully synthetic worked example.
- `scripts/export-ads-to-md.gs`: an optional, untested-by-default Google Apps Script for nightly Markdown mirrors.
- `LICENSE` (MIT) and this changelog.
