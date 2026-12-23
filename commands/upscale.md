---
name: upscale
description: Run a piece of work through the UPSCALE flow from the beginning — Understand, Pick, Split, Code, Accept, Launch — stopping at every gate. Not for images.
argument-hint: "<ticket URL, defect id, bug description, or feature request> [quick|standard|deep]"
---

# /upscale

Run this work through the UPSCALE flow: $ARGUMENTS

If a track argument is supplied, propose it with a one-line reason and get confirmation. Otherwise propose one at the very start, starting from `defaults.size` if set, but raise it if the risk or facts require. If `defaults.autopilot` is on, offer autopilot at the same time. The person confirms both. Risk may require a higher track.

If nothing was given, ask what the work is before doing anything else.

## How to run it

1. Load the `upscale` skill. Read `references/stages.md` for tracks and **Understand only**, and
   `references/progress.md`, `references/chat.md`, `references/config.md` and
   `references/templates.md`. Then, in this order:
   - Merge the settings (this session, the run's `CONFIG` line, personal file, team profile,
     built-in).
   - If a run file for this ticket exists, resume from it. Otherwise create it with the ticket id,
     `CONFIG`, and `STATE` "Understand · in progress" (`TRACK` "not confirmed yet").
   - Show the start guide, the settings table once (not a gate) and the first board.
   - Run readiness before planning.
2. Start at **Understand**. Do not skip ahead because the fix looks obvious — the number is
   the point, not the fix.
3. Write the stage's output into the run file in the fixed shape from `references/templates.md`.
   Tell the person the short plain version, as in `references/chat.md`.
4. Show the board, then state the gate and **stop**. Do not begin the next stage, and do not keep working while
   the gate is discussed.
5. When the gate opens, write what the stage produced into the run file, then read the next
   stage's section and repeat.

The run file is created in step 1, before the first board. Update it at every gate — the shape is in
`references/templates.md`. It is what lets this run survive a lost session, change hands, and
be evaluated weeks later by `/upscale-check`.

## The stages and their gates

| Stage | Gate |
|---|---|
| Understand | Problem agreed, and it carries a number — trailing for a fix, leading for new work |
| Pick | One approach chosen, one target metric agreed |
| Split | Plan approved, permissions cleared |
| Code | Every chunk meets its criteria, then the full suite |
| Accept | A human exercised it in a real environment, all gates green from runs you did yourself |
| Launch | PR with proof, rollout and revert threshold named, follow-up filed with an owner |

## Standing rules for this run

- Agents write the code. **Nothing leaves the machine without the person asking** — no push,
  no PR, no ticket writes, no deploys. The two exceptions, each after the person's yes for this
  run: ticket sync (`references/ticket-sync.md`) and pushing agreed fixes to this PR's branch
  (`references/after-pr.md`).
- **Launch ends at the merge.** After the PR opens, look after it until it is merged or closed.
  Never merge it (`references/after-pr.md`).
- **A new requirement is a new run.** Do not fold it into this one.
- At Understand, propose the skills that fit this ticket; the person can say "use <skill>" or
  "don't use <skill>" at any time (`references/skills.md`).
- Chunks run one at a time unless Split proved them independent. Where it did,
  `/upscale-wave` dispatches them together and joins them.
- Never paste file contents into the conversation — cite a path and a line number.
- A claim of green is not evidence. Re-run the gates first-hand, with real numbers.
- Abort is a valid outcome at Understand and Split. Say it and stop.
- Two rounds on any disagreement, then put both positions to the person.

If the person would rather batch the gates, use `/upscale-autopilot` instead.
