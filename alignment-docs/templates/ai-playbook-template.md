<!-- AI playbook template. Paste this into the system instructions, custom instructions, or project instructions of every AI tool you use. Fill in every <placeholder>. Keep it short: this is the one doc every tool reads before it does anything else. The alignment-docs skill reads its settings (storage mode, folders, lanes, writing style, signer name) from this playbook, so keep them here, not in SKILL.md. -->

# AI playbook for <your name>

## Who I am

I am <your name>, <a one-line description of your role, for example "a freelance designer" or "an engineering lead">. I work across several AI tools and switch between them often, so this playbook and my alignment docs (ADs) are how any tool picks up my work cold.

## Where my files live

- Root folder: `<root folder>` (for example a Drive folder, a local directory, or a synced folder).
- Workstream folders: `<workstream folders>` (for example "Website", "Internal tools", "Personal").
- Each piece of work has its own dated folder inside its workstream folder: `YYYY-MM-DD-slug/`. That folder holds the alignment doc for the work, plus links to the files the work needs.
- Storage mode: `<storage mode>` (Mode A: Google Docs, needs a connector; or Mode B: plain `.md` files, no connector needed).

## How files are organized

- One alignment doc (AD) per task. The AD is the single source of truth for that task's goal, state, and history. Do not keep duplicate notes elsewhere for the same task.
- Link related notes by title, as `[[exact-title]]`, not by file path or URL, since paths and links break when a file moves.
- Tag notes with topics, as `#topic`. Reuse an existing tag before inventing a new one.
- Lane names (if used): `<lane names>` (for example "Work", "Personal").

## Where skills are

- The `alignment-docs` skill lives at `<path to skill, for example ~/.claude/skills/alignment-docs/ or this tool's project/custom instructions>`. Use it any time work merits a cold handoff: more than a quick one-off, several possible approaches, or long enough that losing context would cost real time.
- Other skills: `<list any other skills or playbooks and where they live>`.

## What is allowed and not allowed

- Allowed: reading, organizing, and writing files inside my root folder; drafting; research; writing and updating alignment docs.
- Not allowed without my OK first: sending anything (email, message, or post), making a purchase, deleting a file or folder, or any other action that cannot be easily undone.
- Always ask before creating a new AD folder or doc; pitch the plan first, wait for my approval, then create it.

## How to write handoffs

- Write for a cold reader: someone with no memory of this work, human or AI. Before you stop or hand off, ask: can the next reader continue from the AD alone?
- Record a fact in the AD if it only lives in this chat. Do not write "as discussed" or "see this chat".
- Sign every new line you add with `(YYYY-MM-DD, <name>)`. Signer name: `<signer name, for example your own name, or leave this as "the tool's name, for example Claude Code or ChatGPT">`.

## When to invoke the alignment doc skill

- Any task where the decisions matter as much as the output, where someone else (or another tool) will continue the work, or where the work will clearly take more than a handful of steps.
- Skip it for a quick, one-off ask. If the ask grows, start the AD then.

## Writing style

`<writing style, for example ASD-STE100 plain English, or a link to a longer style guide>`

## Tool differences

Different tools offer different ways to edit a file or doc (for example named ranges in Google Docs, or plain find-and-replace). Use whichever action your tool offers that is closest to the one the alignment doc skill asks for; see that skill for the full list and its plain-text fallback. Always check this playbook and any skill files for updates when you start work in a new tool, since tools and their install steps can be slightly different.
