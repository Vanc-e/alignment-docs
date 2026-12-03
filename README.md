## Alignment docs

Alignment docs keep any AI tool on the same page as you. You get two things: an AI playbook that every tool reads first, and one alignment doc (AD) per task that records the goal, where things stand, and every decision so far. When you hit a usage limit or switch to your phone, the next tool reads the AD and keeps going.

<!-- TODO(Vance): video. GitHub READMEs cannot embed a LinkedIn or YouTube player. Two options:
     1. Edit this file on github.com, drag the .mp4 into the editor, and GitHub turns it into an inline player. Put the URL it gives you on its own line here.
     2. Add a thumbnail image at assets/video-thumbnail.png and link it to the LinkedIn post:
        [![Watch the 5-minute walkthrough](assets/video-thumbnail.png)](LINKEDIN_POST_URL)
     Then delete the placeholder line below. -->

> **Video:** the 5-minute walkthrough goes here.

### Why I built this

Most people keep one big chat per task. They brainstorm there, draft there, and bring side threads back to it. That chat gets more valuable every day, and it's stuck in one tool. So what happens when you hit your usage limit, or want to switch tools?

I tried second brains first: Logseq, Mem, Obsidian, Notion, and even my own MCP server. Each one was another app to keep up. And most work setups won't approve a custom plugin, so my context looked different in every tool.

Then I noticed that almost all the context I use every day already sits in Google Drive. That's where my teammates and my work documents are. So I kept Drive and taught my AI tools how to manage it. The memory lives in the files, not in the chat.

### How it works

```mermaid
flowchart LR
    P["AI playbook<br/>(in every tool)"] --> A["Tool A<br/>pitches a plan"]
    A -->|you approve| F["Dated folder + AD<br/>in Drive or a folder"]
    A -->|logs each step| F
    F -->|limit hit, or you switch| B["Tool B<br/>reads the AD first"]
    B -->|continues from Next:| F
```

1. **The playbook** sits in every tool's standing instructions. It says who you are, where your files live, how they're organized, and what needs your OK. It's also where this skill's settings live.
2. **The skill** teaches a tool how to file, work, update and pick up an AD.
3. **The AD** is one doc per task. A tool pitches it to you first. Once you approve, the tool creates a dated folder for the task (your "ticket"), with the AD and links to the files the work needs. As the work moves, the tool asks you the decisions only you can make and logs each step.

### What's in an AD

| Part | What it holds |
|---|---|
| **Goal** | Why you're doing the task. It stays put. |
| **Initial state** | Where you started. Written once. |
| **Target state** | What done looks like. It can change as you learn more, and the AD records each change. |
| **Current state** | Where things stand now, and what's next. Rewritten at every update. |
| **Path** | Every step and decision so far, in order. It only grows at the end. |

Here's a full example, with made-up names: [examples/website-redesign-alignment.md](alignment-docs/examples/website-redesign-alignment.md).

### Quick start

Start with one tool. Add the others once the first AD works.

1. **Fill in the playbook.** Copy [ai-playbook-template.md](alignment-docs/templates/ai-playbook-template.md), fill in every `<placeholder>`, and paste it into your tool's standing instructions.
2. **Install the skill.** Pick your tool in the [install guide](docs/install.md).
3. **Start a task.** Use the start prompt below, point it at any context you already have, approve the plan, and watch the AD fill in.

A full walkthrough of your first task is in [docs/getting-started.md](docs/getting-started.md).

### Install

| Tool | Short version |
|---|---|
| Claude (claude.ai) | Upload the `alignment-docs` folder as a zip in your skills settings. |
| Claude Code | Copy `alignment-docs/` to `~/.claude/skills/`. |
| ChatGPT | Upload `SKILL.md` to a Project or custom GPT, plus a one-line pointer in its instructions. |
| Codex | Copy `SKILL.md` into `AGENTS.md` or Codex's skills folder. |
| Gemini | Upload `SKILL.md` to a Gem, plus a one-line pointer in its instructions. |
| Anything else | Put `SKILL.md` wherever the tool keeps standing instructions. |

Step-by-step versions, and what each tool needs to reach your files: [docs/install.md](docs/install.md).

### Prompts you'll use

**Start a task:**

> Use the alignment-docs skill: pitch me a plan for `<task>` with Goal, Initial state, Target state, Current state and Path, and wait for my OK before you file it. Read related context here to form your understanding: `<links, files, folders, or pasted notes>`.

The last sentence is optional, but it's where most of the value starts. Point the tool at what you already have: meeting notes, a brief, an email thread, a folder, or a chat you paste in. The tool reads it before it pitches, so the plan starts from your context, not a blank page. The AD then lists those sources under "How to pick this up", so the next tool reads the same context.

**Pick up in another tool:**

> Use the alignment-docs skill: read `<path or link to the AD>` and pick up the work from its Current state.

**See what's open:**

> Use the alignment-docs skill: list my open ADs in `<root folder>`, with each one's status and its "Next:" line.

**Stop cleanly:**

> Stop here. Update the AD so another tool can pick this up.

More prompts, and what happens as a task grows: [docs/everyday-use.md](docs/everyday-use.md).

### Where ADs live

| | Mode A: Google Docs | Mode B: Markdown files |
|---|---|---|
| Needs | A Google Drive connector that can edit Docs | A tool that can read and write files in a folder |
| Best for | Work you share with people, and working from any device | Local or git-based work, and Obsidian users |
| An AD is | A Google Doc in a dated Drive folder | A `.md` file in a dated folder |

ADs link to each other as `[[exact-title]]` and tag topics as `#topic`, the way Obsidian writes them. In Mode B, you can open your root folder as an Obsidian vault and the links work as they are.

### Limits

- **The tool must reach your files.** "Any model, any provider, even a local model" holds only when the tool can read and edit the files: a Drive connector for Mode A, or folder access for Mode B. A tool that can only create files, not edit them, will make a new copy at every update. Use Mode B there.
- **Skill updates are per tool.** When a new version comes out, you update each tool's copy. Your settings live in the playbook, so an update doesn't wipe them.
- **One AD holds about 30 steps.** After that, the tool starts a "part-2" AD that continues the first. This keeps each AD short enough to read cold.
- **It comes from my own setup.** The method grew out of my daily work with Claude, ChatGPT/Codex and a Grok bot on Google Docs. This public version is new, and I'm moving my own setup onto it. Your tools and connectors may name their edit actions differently. If something breaks, [try the handoff test](docs/try-the-handoff.md) and open an issue with what you saw.

Questions: [docs/faq.md](docs/faq.md).

### What's in this repo

```
alignment-docs/            the skill: install this folder
  SKILL.md                 the instructions a tool follows
  templates/               blank playbook and blank AD
  examples/                a filled-in AD (all names made up)
  CHANGELOG.md, VERSION
docs/
  install.md               per-tool setup
  getting-started.md       your first task, step by step
  everyday-use.md          the daily loop, and what happens as work grows
  try-the-handoff.md       test the tool-switch claim yourself
  faq.md
```

### License

MIT. See [LICENSE](LICENSE). Current version: 2.0.0 ([changelog](alignment-docs/CHANGELOG.md)).

Built by Vance Targa. I write about this approach in my Context Is Capital series on Medium. <!-- TODO(Vance): add Medium and LinkedIn links. -->
