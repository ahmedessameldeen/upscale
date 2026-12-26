---
name: upscale-brief
description: Write a self-contained implementer brief for one chunk of an approved UPSCALE plan — with the source material pasted in, acceptance criteria, a gate command, and standing authorisation.
argument-hint: "<chunk number or name>"
---

# /upscale-brief

Write the implementer brief for: $ARGUMENTS

If no chunk was named, list the chunks from the approved plan and ask which one. If there is
no approved plan, stop — briefing before Split is how an implementer ends up inventing
the requirement.

## The two rules that make a brief work

**Context parity.** The implementer gets the same material the orchestrator has — ticket text,
defect detail, design spec, decisions already made — **pasted into the brief, not linked**. An
implementer without the ticket invents a requirement. One that has it can argue with it, and
that argument is worth having. Where the agent cannot reach a source, carry the content
across yourself.

**Standing authorisation.** Include it explicitly, or the reply comes back as a design and the
question "shall I proceed?". Split was the planning; the brief is the approval.

## How to run it

Load the `upscale` skill and read `references/templates.md` for the brief shape.

1. One chunk per brief. Three files or fewer. Riskiest chunk first and alone; a chunk that
   defines a contract also runs alone.
2. Self-contained — assume no memory of the repo.
3. Cite conventions by `path:line`; do not paste whole files. Cheap for you, cheap for them.
4. Dial effort per chunk, not per task: use the model and effort set in `references/config.md`;
   if none is set, the tier from the plan (`references/parallel.md`, "Which model does which
   work"). If `code_style` is ponytail, add the brief's code-style section.
5. State plainly: **do not commit, do not push.**
6. Give the exact gate command that must pass.
7. Fill the Skill section: the agreed skill, how to load it, and its rules for this piece,
   quoted, or "none" (`references/skills.md`). A brief without it is not sent.

## After the brief comes back

Review the diff against **that chunk's** criteria and run **that chunk's** gate first-hand,
before the next chunk begins. Findings get fixed *or defended* — when a defence is right, drop
the finding and say so plainly.

Two failures on one chunk means the plan was wrong. Go back to Split. Do not grind.

## Briefing into a wave

When this chunk is dispatched alongside others, the brief needs two more sections — its own
worktree, and one line per sibling chunk saying what it owns so nobody edits the same file or
invents the same helper twice. `references/parallel.md` has the rules; `/upscale-wave` dispatches
and joins a whole wave.
