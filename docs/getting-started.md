## Your first task, step by step

This walks through one small task from start to finish, so you know what to expect at each step. It assumes you finished the [install guide](install.md) for one tool.

Pick a real task that takes more than one chat but less than a week. For example: plan a team offsite, compare three vendors, or rewrite a landing page.

### 1. Ask for a plan

Send the start prompt:

> Use the alignment-docs skill: pitch me a plan for `<task>` with Goal, Initial state, Target state, Current state and Path, and wait for my OK before you file it. Read related context here to form your understanding: `<links, files, folders, or pasted notes>`.

**Give it context.** The last sentence is optional, but use it whenever you have something. For example:

- the meeting notes or transcript where the task came up,
- a brief, a spec, or the email thread with the request,
- a folder that already holds the work,
- a chat with another AI tool, pasted in.

The tool reads these before it pitches, so the plan starts from what you already know. They also become part of the AD: the tool lists them under "How to pick this up", and writes any fact that exists only in pasted text into the AD itself. That way the next tool gets the same context without you giving it again.

**What you'll see:** a short pitch with the five parts filled in, plus the first planned steps. Nothing is created yet.

**What to do:** push back on anything that's off. The Goal is the part that matters most, because it doesn't change later. The Target state (what done looks like) can change as you learn more.

### 2. Approve, and the tool files the AD

Say "OK, file it."

**What you'll see:** the tool creates a dated folder in your root folder, for example `2026-12-03-team-offsite/`, with the AD inside it (`team-offsite-alignment`). It gives you the title and the link.

Open the AD. It's a normal doc, and you can read it top to bottom.

### 3. Answer the decisions, one at a time

The tool finds the choices only you can make, such as the budget or which option to pick. It asks them one at a time. Each question gives a little context, a few options, and its recommendation.

**What to do:** answer each one. The tool records every question and answer in the AD's Path, so a later tool won't ask again.

### 4. Approve the path

The tool lists the remaining steps in order, in the AD's "Next:" line. It waits for your OK. Silence isn't approval.

### 5. Let it work

After your OK, the tool works through the steps on its own. It stops only for:

- sending anything (an email or a message),
- deleting or overwriting anything,
- a login,
- a new decision.

It updates the AD every few steps, after each decision or surprise, and before it stops. Each line it writes ends with the date and the tool's name, so you can see who did what.

### 6. Switch tools on purpose

This is the part worth testing early. Partway through, tell the first tool:

> Stop here. Update the AD so another tool can pick this up.

Then open a second tool (set up the same way) and send:

> Use the alignment-docs skill: read `<link to the AD>` and pick up the work from its Current state.

**What you should see:** the second tool reads the AD, says where the work stands, and continues from "Next:". It shouldn't ask for anything the AD already records.

You can also ask in plain words, without the link: "Where are we on `<task>`? What decisions are needed from me?" The tool finds the AD in your root folder and answers from it. Once this works, it's how you'll pick up work most days.

If it does ask, the AD is missing something. Note what it asked for. That's the gap to fix in how you (or the first tool) write the AD. For a stricter version of this check, see [try-the-handoff.md](try-the-handoff.md).

### 7. Finish

When the Target state is met, the tool sets the AD's status to Done and says what's finished, what's partly done, and what you need to do by hand.

The folder stays as the record of the work. Anyone, human or AI, can open it later and see what was decided and why.

### Next

Read [everyday-use.md](everyday-use.md) for the prompts you'll use daily, and for what happens when a task grows past one AD.
