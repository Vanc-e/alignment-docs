---
name: alignment-docs
description: >-
  Use when work merits an alignment doc (AD), also called a ticket or handoff
  doc: create, update, split, read, work or pick up an AD, including when the
  user switches AI tools partway through a task, or asks where a piece of work
  stands and what needs their decision, so any agent or person can continue
  the work cold.
metadata:
  version: 2.0.0
---
# Alignment docs

## What an AD is

An alignment doc (AD) is a living record of one piece of work: one doc per task. The agent writes it as the work moves. It tells one continuous story: where we started, where we are going, what we did, what we found, and where we are now. A reader with no memory of the work, human or AI, reads it top to bottom and can continue the work. The AD is the cold handoff: anyone, or any AI tool, who opens it next can pick the work up with no other context.

The AD is not a patchwork of edits. It is one coherent narrative.

## When to use it

- Use an AD when the decisions matter as much as the output: work that someone else (or another agent) will continue, work with several possible approaches, or work long enough that losing the context would cost real time.
- Skip it for a simple, one-off ask. If the ask grows, start the AD then.
- When the user says to use this skill for a long-running task ("use the AD skill to keep track of your work"), file and update the ADs on your own, with the rules below. The user reviews the work by reading the ADs.

## Storage modes

An AD works the same way in either mode. Pick one per workstream and record it in your playbook (see "Your settings"). Every rule below, including the layout, the section rules, and the four flows (create, work, pick up, update), works the same in both modes. Only the mechanics of making an edit differ.

**Mode A: Google Docs** (optional; needs a Drive/Docs connector or API)

- Each AD is a Google Doc. Google Docs edit in place, keep their own version history, and open on any device.
- Use this mode when your tool has a Google Drive/Docs connector or API access, and the files already live in Drive.
- See "Google Docs details" under "Update an AD" for the API-specific parts (named ranges and so on).

**Mode B: Markdown-only** (no connector needed)

- Each AD is a plain `.md` file in a folder: a local directory, a synced folder (Dropbox, iCloud, a work drive's desktop sync), or a git repo. Any tool that can read and write text files can use this mode.
- File name: `<slug>-alignment.md`. Folder: `YYYY-MM-DD-slug/`.
- Edit the file in place. If you want version history, let the folder's own sync or git history provide it.
- A map AD is `<slug>-map.md`; a pin AD is `<slug>-NN-<pin-slug>.md`; a continuation is the old file name plus `-part-2.md`, in the same folder as the AD it continues.
- Where this skill describes a Google Docs API action (for example a named range), the Mode B equivalent is: find the section by its Markdown heading (`## Current state`, `## Target state`, and so on) and edit the text between that heading and the next one.

## Where ADs live

- One AD per sub-task (one piece of work). A workstream, such as a client project or a personal app, can have many ADs, one for each sub-task. For example, a workstream "Website" can have an AD "Homepage redesign", and later "Homepage redesign part 2" when the first AD reaches its step limit.
- 1 folder = 1 sub-task. Put the folder inside its workstream's folder (or, in Mode B, its workstream's root). Name it with the start date and a short slug, for example `2026-11-03-homepage-redesign`. The folder, plus links to the files the work needs, is sometimes called a "ticket".
- Each AD has a stable, unique slug as its title (Mode A) or file name stem (Mode B). Other notes link to an AD by that slug, so do not rename it: simple AD `<slug>-alignment` (for example `design-system-alignment`); map AD `<slug>-map` (for example `research-x-map`); pin AD `<slug>-<NN>-<pin-slug>` (for example `research-x-01-sources`, NN in order of creation); continuation is the old title plus `-part-2`, then `-part-3`.
- Pin ADs and continuations go in the same folder as the AD they come from.

## Simple AD or map AD

Decide once, when you create the AD. The default is a simple AD. Suggest a map AD only if at least two of these are true: the work has parts that each have their own checkable "done"; the parts can run in separate sessions or by separate agents; the route is not clear yet, so decisions must come before the steps can be written; the work will clearly go past 30 steps. Ask the user before you create a map AD, and say which conditions are true.

A map AD is the index of a bigger piece of work. It has the same layout as a simple AD. Its Path records the pin ADs it created and their results. A pin AD is one part of the map: it has its own Goal, Target state and Path, and it reports back to the map when it ends.

## Layout

Use this order. In Mode A, use Heading 1 for the title, Heading 2 for sections, Heading 3 or 4 only if a section needs it, and the document's default font with no other formatting. In Mode B, use the same heading levels in Markdown (`#`, `##`, `###`).

1. **Title**: the slug.
2. **Header**: two short paragraphs. **Context**: what the work is, and the folder link (the only link to the folder itself in an AD). **How to pick this up**: what to read first, which source documents to open, and which writing rules to use.
3. **Connections**: two lines. **Related**: up to about 5 notes, as `[[exact-title]]`, that this AD follows from, cites or continues. **Tags**: 3 to 6 topics, as `#topic`.
4. **Current state**: where the work is now, and what is next.
5. **Goal**: where we are going and why.
6. **Initial state**: where we started.
7. **Target state**: what done looks like.
8. **Path**: the steps done so far and the decisions made along the way (Path and decisions), numbered, always the last section. The heading stays "Path".

Goal, Initial state, Target state, Current state and Path are the five parts of an AD.

End each line or paragraph with its date and the name of who wrote it, `(YYYY-MM-DD, <name>)`. The name is the tool or person that made the change, for example `(2026-11-15, Claude Code)` or `(2026-11-15, Alex)`. Whoever updates an AD signs each line they add or rewrite, so that a reader can see when the AD was last picked up, who made the newest change, and which chat to go back to if work was done but not recorded. One exception: Current state is rewritten as a whole, so sign it once, at the end of its last paragraph. Older lines with a date only stay as they are.

## Section rules

**Current state**

- Start with a status word: Todo, In Progress, Done or Canceled. Success or failure goes in the text, not the status. Then say where the work is now, what we are waiting on, and what is unknown. End with "Next:" and the planned steps; future steps live here, not in Path.
- In a map AD, add "Unmapped:": parts of the work known to exist but not yet a clear step. Keep them rough, and move them to "Next:" or a pin once clear.
- Rewrite the whole section at each update; do not stack dated blocks. The other sections hold the history.
- Use plain paragraphs only; start a list item with a typed "- ". (In Mode A, a named-range swap gives every new paragraph the style of the section's last paragraph, so a section cannot mix plain lines and bullets. Keep the same style in Mode B for consistency.)

**Goal**

- The purpose of the work. It can be high-level and opinionated (for example, "the reader can act on it without asking us"). Do not change the Goal; if it no longer fits the work, create a new AD (see "New ADs").

**Initial state**

- Why the work was picked up: the trigger, the context, and the picture on day one. Write it once; never edit it after the first save.

**Target state**

- What done looks like, concrete enough to check (for example, "a page in the style of X that covers 1, 2 and 3"). It holds the current target only; write every line as a bullet, history lines too, so the section has one paragraph style. Edit details freely when they change (names, dates, version numbers), without recording the change.
- When what "done" means changes, replace the target and add one history line: "Changed at step 5. Before: <old target in one line>." Put the reason in that Path step, not here.
- In a map AD, add "Out of scope:" lines for work that is ruled out and does not come back into the map; if it is needed later, it gets a new AD.

**Path**

- A short, honest, numbered list of what we did and found: decisions, pivots, failures, sign-offs and gotchas. Only steps that are done; planned steps go in Current state under "Next:", so Path only grows at the end.
- Put each finding in the step that produced it. Write a gotcha as its own paragraph after its step: "Gotcha: ...", written so it holds for any tool, or names the tool if it applies to one only.
- Record a sign-off as a dated line in its step: "Alex signed off on the copy. (2026-11-15, Alex)". Sign every new Path step with the date and your name.
- Past steps stay word for word; do not rewrite or reorder them. If a past step turns out wrong, write the correction in the current step, with a short pointer such as "(Corrected in step 9.)". Do not change the old text.

## Writing rules

- Write for a cold reader: someone with no memory of the work, human or AI. Before you save, ask: can this reader continue the work from this AD and the notes it cites?
- Readable before short. Cut repetition and dead detail. Do not compress meaning into jargon. Cite a source by title or link instead of copying it in.
- Write each fact into the AD if it lives only in a chat. Do not write "as discussed", "this chat" or "see memory".
- Use the project's own terms, and the writing style in your playbook.

## Connections

- Link notes by keyword, not by a file or Drive link: a link by path or URL breaks when a note moves, is deleted or is rewritten. The one exception is the folder link in the header's Context paragraph, since the folder is the sub-task's home and stays in place.
- **Related** holds specific notes as `[[exact-title]]`, added only for a real dependency (this AD follows from it, cites it or continues it), not for "similar". **Tags** hold topics as `#topic`; search for tags already in use first and reuse one if it fits, rather than creating a synonym (for example `#ai-gov` next to `#ai-governance`).
- To follow a `[[keyword]]`, search for a file or Doc with that exact title. Update Connections in the same write as the rest of the AD update.

## Create an AD

1. Check that no AD for this work already exists (search for the slug and the topic). If one exists, continue it (see "Pick up an AD").
2. Read first: any context the user points you to (links, files, folders, pasted notes or chats), then the notes, tickets and source documents related to the work. Cite the date of each one that you use. In the AD, list the sources the next reader needs under "How to pick this up", and write any fact that exists only in pasted text or in the chat into the AD itself.
3. Decide simple or map AD (see above).
4. Align before you file: pitch the user a short plan with the Goal, the Initial state, the Current state, the Target state and the planned steps (the first "Next:"). Add known details where necessary. Change the plan until the user approves it. Do not create the folder or the AD before the approval.
5. Once approved, create the folder (the ticket) and the AD with the layout above. Mode B: create `YYYY-MM-DD-slug/`, then write `<slug>-alignment.md` inside it with Markdown headings as in "Layout", and add links to the files the work needs. Mode A: create the Drive folder, then the Google Doc; you can create it from Markdown text, since Google Drive converts headings and lists. In that Markdown, write Path step numbers as `1\.` and typed list items as `\- `, so they stay plain text and do not become real lists (see "Google Docs details" for why, and for the named-range step). Target state lines can be normal Markdown bullets.
6. Write the approved Initial state, Goal, Target state, and Current state with the first "Next:" steps.
7. Tell the user the AD's title and where it lives (path or link), then continue with "Work an AD".

## Work an AD

After the AD is filed, work it in three phases: questions, path approval, then execution.

**1. Questions (decisions)**

- Find the decisions the planned steps need. A decision is a choice only the user can make, or a choice that changes a step; a fix with one clear answer is not a decision, so do not ask about it.
- Ask one question at a time and wait for the answer. Each question has: a little context in the project's own terms; the source, quoted word for word, with its date; a few clear options (usually two to four); and your recommendation. Keep each question simple; do not ask about two decisions at once.
- When the questions are done, add one step at the end of the Path: "Gather answers to blocking decisions", with one sub-bullet per decision (typed "- "): the question, the context a cold reader needs, the answer, and the date. New decisions later get a new step in the same form; do not edit the earlier step.

**2. Path approval**

- Give the user the list of decisions still open (real decisions only), then propose the path: the planned steps in order, with details from the answers, written into "Next:" in Current state.
- Do not start before the user approves the path. Silence is not approval.

**3. Execution**

- After approval, do the steps on your own; do not stop to ask permission for each one.
- Stop only for: a send (email or message), a destructive step, a login, or a new decision (use the question form above).
- Add each completed step to the end of the Path with its findings. Replace Current state so "Next:" shows the next step. Follow "Update an AD" for when to write.
- At the end, or when you stop, tell the user what is done, what is partly done, and what they must do by hand, and write the same in the AD.

## Pick up an AD

- **Status questions.** The user may ask in plain words, for example "Where are we on the website redesign? What do you need from me?". Find the AD: search the root folder from the playbook for a title or topic that matches, and if several match, ask which one. Read it, then answer with the status, the next step, and every decision that waits on the user, each with its context and options. Do not start the work until the user says to.
- Read the whole AD first, then the notes and sources that its header and Connections name. Cite their dates.
- Current state shows where the work stopped and which step is next. Continue from that step. Do not start the work again.
- If "Next:" needs a decision that is not in the Path yet, use the question form in "Work an AD" first.
- If the AD and the facts do not agree (for example, a step is done but the AD does not show it), tell the user, then record it in a new step at the end of the Path.

## Update an AD

**When**

Update after every 3 completed steps; at once after a decision, a pivot, a gotcha or a failure; before a risky or permanent action; before you hand back to the user or stop; and before compaction, if you can tell it is near (for example, a context warning). Backstop: do not go more than about 20 to 30 tool calls without an update. When the user asks for a change to the AD, make it with the same edits.

**Check before you write**

1. Read the AD's current Current state, Goal and Target state again.
2. Compare the recent work with the Goal and the Target state. If the user said the target moved: record the move (history line plus Path step). If the work suggests the target should move, but the user did not say so: ask the user first, and give the reason; write after the answer. If the Goal no longer fits the work: suggest a new AD, and do not write the update yet. If there is no move: continue.
3. Check the limits (see "New ADs").

**Write**

Edit in place; do not create a new copy of the AD, and edit directly, not as suggestions. Make only these edits: add done steps to the end of Path (Mode B: append under `## Path`; Mode A: see "Google Docs details"); replace Current state, including "Next:" (Mode B: replace the text under `## Current state` up to the next heading; Mode A: see "Google Docs details"); replace Target state the same way, only when it changes; update Connections by replacing the exact current Related or Tags line.

In either mode, when you edit a section by its heading, watch for three traps. None of them loses data, but each one breaks the formatting: a search for "Current state" can also match that phrase in body text, so read the whole AD and pick the line that is actually the heading; do not delete the last line break before the next heading, or the new text merges into that heading line; and in Mode A, text inserted at the start of a heading can come out as a heading, so insert into an empty normal paragraph, or set the style to normal text.

**Google Docs details (Mode A, optional)**

- **Add a Path step:** `insertText` with `endOfSegmentLocation`. Start each new step with a new paragraph and its number as text. If the paragraph before it is a real list item (a bullet or a numbered list), the new step inherits that list style; remove it with `deleteParagraphBullets` on the new text in the same request.
- **Replace Current state or Target state:** mark both as named ranges (`current-state`, `target-state`) when you create the AD, and replace their content with `replaceNamedRangeContent`. Named range names are not unique: a Doc can hold two ranges with the same name, and a replace by name replaces every one of them, which can wipe another section. So before you create a named range, delete any range with that name (`deleteNamedRange` by name). When you replace, use the range's `namedRangeId`, not its name, if your tool allows it.
- **Update Connections:** `replaceAllText` on the exact current line.
- If a named range is missing or your tool has no named-range action, use the heading fallback, then recreate the named range if supported (deleting any old range of that name first).

Text added through the Docs API is plain text, not Markdown: no backticks or asterisks. These are standard Google Docs API (`documents.batchUpdate`) requests; use the closest match if your tool names them differently.

## New ADs

Check in this order:

1. **The Goal changed.** Create a new AD. Its Initial state cites the old AD: "Follows from: [[old-title]], step N." Add a last step to the old AD pointing to the new one, and set the old AD's status to Done or Canceled.
2. **The AD has 30 Path steps.** Create a continuation with the same Goal and Target state. Its Initial state is the old AD's Current state, copied word for word, plus "Continues [[old-title]]." Add a last step to the old AD: "Continued in [[new-title]]." Set the old AD's status to Done.
3. **This is a map AD, and the next part has its own done.** Create a pin AD (see below).
4. **A new sub-task in the same workstream.** Create a new AD in its own folder. Do not add unrelated sub-tasks to an existing AD.
5. Otherwise, continue in the same AD.

**Pin ADs**

- Create a pin only if all of these are true: the current AD is a map AD (a simple AD never creates pins; ask the user if a simple AD should become one); the part has its own checkable "done"; it will take more than about 5 steps; an agent can work it in a fresh session with only the map and the pin AD as context.
- One level only: a pin AD never creates its own pins. In the map's Path, the step that creates the pin names it: "Created [[pin-title]] to ...". The pin's Related line names the map.
- The last step of every pin AD, for any outcome, is "Update the map [[map-title]]": it adds one step to the end of the map's Path, "[[pin-title]]: <status>. <one-line result>."
- A pin only adds steps to the map's Path; it never rewrites the map. The agent driving the map rewrites the map's Current state and plans the next step. A failure is a normal result: record it and continue with a new step.

## Copies of ADs

If the user keeps copies of their ADs elsewhere (for example a nightly `.md` export of Google Docs for a notes app), the AD itself is always the source. Never edit, create or delete a copy by hand.

## Your settings

This skill holds no personal settings, so you can update it without losing anything. It reads them from the user's AI playbook: the standing instructions the user gives every tool (see `templates/ai-playbook-template.md`). Look there for:

- Storage mode: Mode A, Mode B, or a mix by workstream.
- Root folder and workstream folders: where AD folders go.
- Lane names, if the user tags ADs by lane.
- Writing style.
- Signer name: what to sign lines with. If none is set, sign with your tool's name, for example "Claude Code".

If a setting is missing, ask the user once, use the answer, and suggest they add it to their playbook. Until then, use these defaults: ask where the AD folder should go, write in plain English, and sign with your tool's name.
