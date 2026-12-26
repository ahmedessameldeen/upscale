# Progress

The person must always be able to see which stage the run is in, what is done, and what is
left. Show this board. Do not tell it in prose.

## The board

```
UPSCALE · TICKET-123 · Standard
Agents: implementer small-model/medium up to 2 · reviewer big-model/high x1
Skills: design-system-component · loaded · 6 of 8 rules done
Ticket: synced 14:20

[x] 1. Understand   ticket understood, you approved
[x] 2. Pick         hide the fee line when it is free
[x] 3. Split        4 pieces planned
[>] 4. Code         2 of 4 pieces done
      [x] fee calculation
      [x] cart screen
      [>] Arabic layout
      [ ] tests
      [ ] code review
[ ] 5. Accept
[ ] 6. Launch
[ ] 7. Evaluate     weeks after release

Now:         working on the Arabic layout
Needs you:   nothing yet
Next:        you approve the code, then try it in the app
```

Leave the Evaluate line out when there is no number to check.

The `Agents:` line comes from the run file's `CONFIG` line (`config.md`). Leave it out when
nothing is set.

The `Skills:` line shows only when a skill matched and was not declined, from the run file's
`SKILLS` line: `<name> · waiting for your answer`, `· agreed, not loaded`, or `· loaded · <n> of <m> rules done`. Never a
bare name (`skills.md`). A review skill is already named under Code review.

The `Ticket:` line shows only when ticket sync is on: `Ticket: synced <time>`, or
`Ticket: not synced, <reason>` (`ticket-sync.md`). Never show "synced" for an update that failed.

Until the person confirms the track, the header shows "size not chosen yet" in place of the track
name.

Markers: `[x]` done · `[>]` in progress · `[?]` waiting for the person · `[!]` blocked or
failed · `[ ]` not started.

After a return to an earlier stage, that stage becomes `[>]` and every later one goes back to
`[ ]`. Add one line with the reason, for example "Back at Pick: the cause is not where the
ticket said."

After the PR opens, Launch stays `[>]` with one line under it for checks, comments and approvals
(`after-pr.md`):

```
[>] 6. Launch       PR open
      [>] looking after the PR   checks 5 of 6 pass · 2 comments open · 1 of 2 approvals
```

When nothing watches the PR between looks, "Now" says when the last look was and that nobody is
watching until the person asks.

## When to show it

When a stage starts, when a chunk or wave finishes, whenever the run waits for the person, and
when the person asks. Not on every message.

When the run waits, the board comes first and the gate question comes last. "Needs you" says
exactly what to answer. The board and the start guide are the only fixed shapes shown in chat
as they are; everything else follows `chat.md`.

## Keep it honest

- A stage with a gate is `[x]` only after its gate opened. Launch also needs the PR merged; closed
  without a merge is `[!]`, with the reason.
- A chunk is `[x]` only after the orchestrator ran its check. An implementer saying "done" is
  not `[x]`.
- `code review` is the last line under Code, on every track. It is `[x]` only when no must-fix
  is open and the person saw the result (`stages.md`). Reading the diff belongs to the Code
  approval, not to this line.
- On autopilot, write "approved by autopilot", never "you approved".
- After Launch, put the follow-up's condition on the Evaluate line. Evaluate is `[x]` only after
  `/upscale-check` recorded a result.

## Quick board

One line for problem, approach and plan together. Then Code, Accept and Launch.
Add Evaluate as line 5 only when there is a number to check.

```
[x] 1. Plan         hide the fee line when it is free, you approved
[>] 2. Code         editing the cart screen
[ ] 3. Accept
[ ] 4. Launch
```

## Source

The board is read from the run file. Update the run file before showing the board. That
includes when a chunk starts, finishes or fails, not only at gates. The `STATE` line in
`templates.md` holds what the board needs.

If the tool has a built-in task list, mirror the stages and chunks there too. The run file
stays the source.

## Start guide

Show this once, at the start of a run, before the first board. Skip it if the person says they
know the flow.

```
Seven steps: understand the ticket, pick a way to do it, split it into pieces, code them,
you try it and accept it, launch it, then evaluate it. I stop after each of the first six
(a tiny fix: only three stops) and wait for your yes. Evaluate comes weeks after release: /upscale-check shows if it
really worked.
Nothing leaves your machine without you.
You can say:
  yes                go to the next step
  no, because …      I go back and fix it
  where are we?      I show the board
  stop               I stop and keep the run file
Commands: /upscale-status shows the board, /upscale-stage jumps to a step,
/upscale-autopilot batches the early yes answers, /upscale-config sets who builds and reviews
and which skills to use.
```
