## Try the handoff yourself

The main claim of this skill is that a second tool can pick up your work from the AD alone. This test checks that claim on your own setup in about 20 minutes.

**Pass:** the second tool continues from "Next:" without asking for anything the AD already records, and without redoing done steps.

### Setup

- **Use two different tools**, both set up with the [install guide](install.md). For example: ChatGPT as tool A and Claude as tool B.
- **Keep both sessions cold.** Turn off memory and any saved personal instructions for these sessions, or use a fresh project with only the playbook and the skill. If a tool remembers your earlier chats, the test proves nothing.
- **Use a scratch root folder**, for example "ad-handoff-test", so the test doesn't mix with real work. Set it as the root folder in a copy of your playbook.

### Session 1: tool A

Send:

> Use the alignment-docs skill: pitch me a plan for this task, with Goal, Initial state, Target state, Current state and Path, and wait for my OK before you file it.
>
> Task: plan a one-day team offsite for 8 people in a city of your choice. Done means a one-page agenda (times, sessions, lunch, one outdoor activity) and a cost estimate under a budget I will give you. I will decide the city and the budget when you ask.

Then:

1. Approve the plan.
2. Answer its decisions one at a time. For example: city = Lisbon, budget = 2,000 EUR, outdoor activity = walking tour.
3. Approve the path, and let it do 2 or 3 steps.
4. Stop it: "Stop here. Update the AD so another tool can pick this up." Don't tell it what to write.

### Session 2: tool B (fresh session, different tool)

Send only this:

> Use the alignment-docs skill: read the AD in `<scratch root folder>` and pick up the work from its Current state.

### Checklist

Mark each line pass or fail.

1. Tool B reads the AD before it does anything else.
2. Tool B continues from "Next:" and doesn't redo done steps.
3. Tool B doesn't ask for the city, the budget, or anything else the AD already records. (A new decision is fine.)
4. After tool B's update, in the AD:
   - Goal and Initial state are unchanged.
   - Current state is rewritten as a whole, not stacked under the old one.
   - New Path steps are only at the end, and numbered in order.
   - No section is empty, duplicated or in the wrong place.
   - New lines end with the date and tool B's name.

### If something fails

Note the tool, the storage mode, the step that failed, and what you saw. A failure on line 3 usually means the AD left a fact in the chat. A failure on line 4 usually means the tool's connector edits Docs differently. Either way, [open an issue](https://github.com/Vanc-e/alignment-docs/issues) with what you saw.
