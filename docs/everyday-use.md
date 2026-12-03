## Everyday use

Once the first AD works, the daily loop is short: start or pick up, answer decisions, let the tool work, and switch tools whenever you need to.

### The daily loop

1. **Start or pick up.** New work gets the start prompt, plus any context you already have (notes, a brief, a folder, a pasted chat). Work in progress gets the pick-up prompt with the AD's link.
2. **Decide.** Answer the questions the tool can't answer for you.
3. **Approve the path.** The tool works only after your OK.
4. **Check in.** Read the AD's Current state any time. It always says where things stand and what's next.
5. **Switch when you need to.** You hit a limit, change devices, or want a different model. Stop the current tool cleanly, then point the next tool at the AD.

### Prompts

**Start a task:**

> Use the alignment-docs skill: pitch me a plan for `<task>` with Goal, Initial state, Target state, Current state and Path, and wait for my OK before you file it. Read related context here to form your understanding: `<links, files, folders, or pasted notes>`.

**Pick up a task:**

> Use the alignment-docs skill: read `<path or link to the AD>` and pick up the work from its Current state.

**Or just ask, in plain words:**

> Where are we on `<work title or workstream>`? What decisions are needed from me?

The tool finds the AD in your root folder by its title, reads it, and answers with the status, the next step, and each decision that waits on you, with its options. It doesn't start work until you say so. This is the fastest way to start a day, or to check in from your phone.

**See what's open:**

> Use the alignment-docs skill: list my open ADs in `<root folder>`, with each one's status and its "Next:" line.

**Stop cleanly:**

> Stop here. Update the AD so another tool can pick this up.

**Track a long task on its own:**

> Use the alignment-docs skill to keep track of your work on this. File and update the ADs yourself.

With this one, the tool files and updates ADs without asking at each step. It still pitches the plan first, and it still stops for sends, deletes, logins and new decisions.

### When a task grows

The tool handles these cases. It's good to know why they happen.

- **The AD reaches 30 steps.** The tool creates a continuation (`<title>-part-2`) with the same Goal and Target state. The first AD's last step points to the new one. This keeps each AD short enough to read cold.
- **The Goal changes.** If the work is now for a different purpose, the tool suggests a new AD that cites the old one. A Goal that drifts makes an AD confusing to pick up, so a new purpose gets a new doc.
- **The task splits into parts.** For bigger work, the tool can propose a *map AD* (the index) with *pin ADs* (one per part, each with its own "done"). It asks you first. Most work never needs this.
- **A new, separate task comes up.** It gets its own AD in its own folder, not a section in the current one.

### Reading an AD

You don't need to read the whole thing to know where you are:

- **Current state** tells you the status, what's waiting, and what's next.
- **Target state** tells you what done means right now.
- **Path** is the history. Read it when you need to know why something was decided.

Each line ends with a date and a name, for example `(2026-12-03, ChatGPT)`. That tells you when the AD was last touched and by which tool.

### Rules worth knowing

- **Edit the AD, don't copy it.** Every update goes into the same doc. A second copy splits the story.
- **Don't rename an AD.** Other notes link to it by its exact title.
- **Facts from chat go into the AD.** If a decision lives only in a chat, the next tool can't see it.
- **Copies are read-only.** If you export ADs somewhere else (for example to `.md` files for a notes app), the AD stays the source.
