---
name: upscale-status
description: Show where an UPSCALE run stands — the stage, what is done, what is left, what needs the person, and how its PR is doing. Read-only.
argument-hint: "[ticket id]"
---

# /upscale-status

Show the UPSCALE board for: $ARGUMENTS

Load the `upscale` skill and read `references/progress.md`. This command only reads. It starts
no stage, opens no gate, and changes no file or shared tool.

1. Find the run files. They are in `.upscale/` by default, or where the team profile or the
   person says.
2. Pick the run:
   - With a ticket id: use that run.
   - With no argument and one unfinished run: use it.
   - With no argument and several unfinished runs: list them (ticket, stage, needs you) and ask
     which one.
   - With no run found: say so, and say where you looked.
3. Show the board from `progress.md`, built from the run file alone. Do not rely on this
   conversation; it may be a fresh session. If the run file has no `STATE` line, rebuild the
   board from `GATES` and `CHUNKS` and say that you did.
4. Check the run file against what is visible in the repository, read-only. If they disagree,
   say so and show both. For example: a chunk marked done with no matching change. Do not guess
   which one is right.
5. If the run has an open PR, do one look, read-only (`references/after-pr.md`): checks, review
   comments, requested changes, approvals still needed, conflicts, merged or closed. Show it in
   the `looking after the PR` line and the short "PR status" message. Say whether anything is
   watching the PR between looks. Fix, push, reply and record nothing; to act on it, continue
   the run.

A run is unfinished until its PR is merged or closed, or, with no PR, until its Launch gate has
opened.
