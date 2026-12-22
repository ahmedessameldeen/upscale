---
name: upscale-config
description: Show or change which model, effort and number of agents write the code and review it, for this session first. Optionally save them as a personal default.
argument-hint: "[implementer|reviewer <model> <effort> x<count>] [save]"
---

# /upscale-config

Agent settings: $ARGUMENTS

Load the `upscale` skill and read `references/config.md` and `references/chat.md`. The
orchestrator is this session and is not changed here. Everything shown to the person follows
`chat.md`.

## What to do

1. **No argument.** Show the settings table (role, model, effort, count) with where each value
   came from: this session, the run's `CONFIG` line, personal file, team file, or built-in
   default. Then ask what to change.
2. **A change, in plain words or short form.** For example:
   `/upscale-config implementer small-model medium x2, reviewer big-model high x1`
   `/upscale-config code_style ponytail`
   The person asked, so apply it to **this session** at once. Show the new table. Check the
   ranges first: implementer count 1 to 4, reviewer count 1 to 3. If a value is out of range or a
   field is unknown, say so and keep the old value.
3. **`save`.** Show the exact lines that would be written to `~/.upscale/config.yaml` and ask. Write
   the file only after a yes. Never commit it.
4. **`reset`.** Drop the session settings and the run's `CONFIG` values, and show the table again.

## Rules for this command

- If a run is open, write the change to the `CONFIG` line of its run file and say in one line what
  changed and from when. It applies to agents started from then on; running agents finish as they
  are. It re-opens no gate.
- If the tool cannot choose a model or effort, or a `via` tool is missing, say which setting could
  not be applied and what is used instead. Say when more agents will cost more tokens.
- Changing the team file is a normal repo change. Do it only when the person asks for it
  explicitly, and show the exact change first.
- Never touch the settings of any other tool.
- This command changes no approval, check, gate or cap (`references/config.md`).
