---
name: upscale-wave
description: Dispatch one wave of parallel chunks to several implementers, each in its own worktree, then join them, review each diff separately and run the wave gate.
argument-hint: "[wave number, or the chunk ids to run together]"
---

# /upscale-wave

Run this wave: $ARGUMENTS

If nothing was given, read the chunk graph from the run file and propose the next wave — the
chunks, why they are independent, and what stays behind. Do not dispatch until that is agreed.

If there is no chunk graph, stop. Waves are planned at **Split**, not invented at dispatch
time. Go back and build the graph first.

## Before dispatching

Load the `upscale` skill and read `references/parallel.md`.

Check every pair of chunks in the proposed wave against all four tests, and say the answer out
loud rather than assuming it:

1. **Disjoint files** — no path appears in two chunks
2. **No shared contract** — no signature, schema, wire format, resource name or config key that
   one changes and another reads
3. **Independent gates** — each chunk's gate passes with only that chunk applied
4. **No ordering assumption** — no brief says "after the other one"

If any pair fails, they go in different waves. **Assume sequential until proven otherwise.**

Also true before dispatch:

- The **riskiest chunk, and any chunk that defines a contract, runs alone** in its own wave.
- Width is capped at **three or four**, and at `implementer.count` if the person set it lower
  (`references/config.md`). Past that the join review fails before the code does.
- The permission pre-flight covers both surfaces, for every agent, not just the first one.

## Dispatching

For each chunk in the wave:

1. Create its own worktree: `git worktree add ../wt-<run>-<chunk> -b <run>/<chunk>`
2. Write its brief with `/upscale-brief` — self-contained, source material pasted in, standing
   authorisation and its Skill section included. Add two things the serial brief does not need:
   - the slice of the run file that matters: chosen approach, target, decisions from earlier
     waves
   - **one line per sibling chunk** saying what it is doing, and an instruction not to touch
     those files or invent the same helpers
3. State plainly: work only inside this worktree, only these files. Run the gate here. Do not
   merge, rebase, pull, commit to shared branches, or push.
4. Start each implementer with the model and effort from `references/config.md` (or the chunk's
   tier). Say if the tool could not apply them.

**While the wave is running, do not write code yourself.** The orchestrator holds no chunk — it
stays free to read diffs as they land, arbitrate, and re-plan.

## The join

1. **Integrate in the graph's order**, not the order agents finished in. Same order every time,
   so a failure is reproducible.
2. **Review each diff against its own chunk's criteria, separately.** Never review the combined
   diff as one change — that gives four chunks the scrutiny of one.
3. **Run the wave gate** first-hand: the full suite against everything integrated, with real
   numbers.
4. **Hunt the collisions tests cannot see.** Ask explicitly: did any two chunks change the same
   behaviour, invent the same helper under different names, or move the same contract in
   opposite directions?
5. **Remove the worktrees.** A leftover tree is how a later wave builds against stale code.
6. **Write the wave into the run file** — chunks, gate results, collisions found and what was
   done about them.

## Report shape

Write this into the run file. In chat, say in plain words what finished, what went wrong, and
what comes next (`references/chat.md`).

```
WAVE        n · chunks dispatched
ISOLATION   one worktree per chunk · confirmed
PER CHUNK   id · criteria met | not met · its own gate, with real numbers
JOIN ORDER  the order integrated
WAVE GATE   the command, run first-hand · real numbers
COLLISIONS  textual | semantic | duplicate invention | contract drift — or none, checked
VERDICT     green → next wave · red → which two chunks interact, and what now
```

## Stop and ask when

- Two chunks turn out to share a file, a contract or an ordering assumption — the graph was
  wrong, re-plan rather than patch
- The wave gate fails though every chunk passed alone, and one pass does not explain it
- Two chunks changed the same behaviour in different directions
- A chunk fails twice — it stops the whole wave, exactly as in the serial flow
- An agent worked outside its file list — discard that diff and re-brief; do not cherry-pick
  the good parts out of a brief that was not followed
