---
name: upscale-config
description: Show or change which model, effort and number of agents write the code and review it, for this session first. Also turns ticket sync on or off and sets which skill to use for a kind of ticket. Optionally save them as a personal default.
argument-hint: "[implementer|reviewer <model> <effort> x<count>] [ticket_sync on|off] [feedback ask|off] [code_style none|ponytail] [skill <name> for <kind of ticket> [at <step>] | skill <name> off] [save] [reset]"
---

# /upscale-config

Agent settings: $ARGUMENTS

Load the `upscale` skill and read `references/config.md` and `references/chat.md`. The
orchestrator is this session and is not changed here. Everything shown to the person follows
`chat.md`.

## What to do

1. **No argument.** Show the settings table (role, model, effort, count) with where each value
   came from: this session, the run's `CONFIG` line, personal file, team file, or built-in
   default. Under it, list the skills that are set: name, kind of ticket, step, where it came
   from, and "off" or "in use" for the open run. Then ask what to change.
2. **A change, in plain words or short form.** For example:
   `/upscale-config implementer small-model medium x2, reviewer big-model high x1`
   `/upscale-config code_style ponytail`
   `/upscale-config ticket_sync on` (or `off`)
   `/upscale-config feedback off` (or `ask`)
   `/upscale-config skill <name> for <kind of ticket> [at <step>]` (step: `all`, `understand`,
   `pick`, `split`, `code`, `accept` or `launch`; none: `all`)
   `/upscale-config skill <name> off`
   "use my design system skill for design system tickets"
   The person asked, so apply it to **this session** at once. Show the new table. Check the
   ranges first: implementer count 1 to 4, reviewer count 1 to 3, step one of the values in
   `references/config.md`. If a value is out of range or a field is unknown, say so and keep the
   old value.
3. **`save`, or "save as my default".** Show the exact lines that would be written to
   `~/.upscale/config.yaml` and ask. Write the file only after a yes. Never commit it.
4. **`reset`.** Drop the session settings and the run's `CONFIG` values, and show the table again.

## Rules for this command

- The reviewer settings are for the code review at the end of Code (`references/stages.md`). It
  runs on every run and cannot be turned off. A count below what risk asks for is not applied;
  say so.
- If a run is open, write the change to the `CONFIG` line of its run file and say in one line what
  changed and from when. It applies to agents started from then on; running agents finish as they
  are. It re-opens no gate.
- If the tool cannot choose a model or effort, or a `via` tool is missing, say which setting could
  not be applied and what is used instead. Say when more agents will cost more tokens.
- `ticket_sync on` from the person here counts as the yes for this run, or for this session if no
  run is open. Still show the plan of moves once per run. `off` stops syncing at once. Write the
  answer to the run file's `TICKET SYNC` line. Full rules in `references/ticket-sync.md`.
- `feedback off` stops the offer of feedback on UPSCALE; `/upscale-feedback` still works
  (`references/feedback.md`).
- A skill set here follows `references/skills.md`: how it is matched, said to the person (not
  asked, since the person set it), loaded, and what happens if it is not installed.
- Changing the team file is a normal repo change. Do it only when the person asks for it
  explicitly, and show the exact change first.
- Never touch the settings of any other tool.
- This command changes no approval, check, gate or cap (`references/config.md`). Ticket sync is
  the one exception it can set, and only the person turns it on. Pushing fixes to the PR is never
  set here (`references/after-pr.md`).
