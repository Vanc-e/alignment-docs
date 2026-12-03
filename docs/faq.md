## FAQ

### Why Google Docs and not Notion, Obsidian or a database?

Because the files were already there. My work documents and teammates are in Google Drive, so the AD sits next to the work it describes, and anyone I share the folder with can read it. Google Docs also edit in place and keep their own version history, which keeps each AD one story instead of a pile of copies.

If your work lives in a folder or a git repo instead, use Mode B. ADs are plain `.md` files there, and the folder opens as an Obsidian vault.

### Why not just use a tool's built-in memory or projects?

Built-in memory lives inside one tool, and often inside one account. An AD lives in your files, so any tool that can reach them can use it: a different provider, a different device, a local model, or a teammate.

### Does it work with local models?

Yes, if the model runs in a tool that can read and edit your files. A local agent working in a folder is a good fit for Mode B. A bare chat window with no file access isn't.

### What's the difference between the playbook and the skill?

The playbook is about you: your folders, your rules, your writing style, what needs your OK. The skill is about the method: how to file, update and pick up an AD. The playbook changes when your setup changes. The skill changes when a new version comes out. Keeping them apart means a skill update never wipes your settings.

### Why does the tool ask me so many questions?

It should only ask the decisions that are yours to make, one at a time. A choice with one clear answer isn't a decision, and the skill tells the tool not to ask about those. If it asks too much, tell it so in the chat. If a pattern keeps coming back, add a line to your playbook.

### Can two tools work on the same AD at once?

Avoid it. Each update rewrites Current state, so two tools editing at the same time can overwrite each other's status. Stop one tool cleanly before the next one starts.

### Can teammates use my ADs?

Yes. Share the task folder like any other Drive folder (Mode A) or repo (Mode B). A teammate can read the AD cold. If they want their own tools to update it, they need the skill and a playbook of their own.

### Is my data sent anywhere?

The skill doesn't send anything anywhere. Your ADs stay in your Drive or your folder. Each AI tool you use reads them under that tool's own data policy, the same as any other file you show it.

### What's "ASD-STE100"?

It's Simplified Technical English, a writing standard from aerospace maintenance manuals: short sentences, common words, one instruction per sentence. I use it so every model reads the AD the same way. It's optional. Set any writing style you like in your playbook.

### Can I change the skill?

Yes, it's MIT licensed. Keep your own settings in your playbook, and change `SKILL.md` only for the method itself. Then your changes are easy to carry over when a new version comes out.
