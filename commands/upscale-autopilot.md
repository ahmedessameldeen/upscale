---
name: upscale-autopilot
description: Run the UPSCALE flow with the first four gates self-opened and logged, handing back to the person at Accept. For routine work where the approving is the slow part, not the deciding.
argument-hint: "<ticket URL, defect id, or bug description>"
---

# /upscale-autopilot

Run this work on autopilot: $ARGUMENTS

## What autopilot is

It opens the gates it can defend on its own, takes its own recommended option, and keeps
going — then hands back with a record of every decision it made.

It does **not** remove the gates. It batches them: one review at the handover instead of five
conversations spread across a day. Every gate command still runs, every diff still gets read,
every finding still gets argued.

## How to run it

1. Load the `upscale` skill and read `references/autopilot.md` **first**, then each stage's
   section on entry.
2. Before starting, check the work against the good-fit / poor-fit table. If it is a poor fit,
   say so and recommend `/upscale` instead. Do not start a run you expect to abort.
3. Run **Understand → Pick → Split → Code**, opening each gate yourself — after the
   person has agreed the play-back and confirmed the track (`references/autopilot.md`, "About
   the gates").
4. Write a decision-log entry for **every** gate you open, into the run file
   (`references/templates.md`). A gate opened without an entry was skipped, not automated —
   and a log that lives only in this conversation cannot be reviewed after it ends.
5. Stop at **Accept**. Hand back with the manual test script and the decision log. The full log
   stays in the run file; in chat give one plain line per decision (`references/chat.md`).
6. **Launch never runs on autopilot.** It leaves the machine — and it is where the rollout,
   the revert threshold and the follow-up owner get decided, which are the person's calls.

## Hard stops — announce and wait

When one of these fires, say which one, state what you would have chosen, and stop:

- No baseline number and the change alters behaviour
- The evidence contradicts the ticket
- An abort condition fires — already fixed, not worth the cost, another system's problem
- Two approaches score within a hair of each other
- The change is one-way: a migration, a stored format, data already on people's devices
- It touches auth, payments, personal data, deletion, release or signing
- Blast radius is HIGH or CRITICAL
- A chunk fails twice
- A finding is still contested after two rounds
- The change reaches into a submodule or generated code
- Permissions are needed that the pre-flight did not anticipate
- A high-risk chunk, or one that failed its check, needs a model choice (`references/config.md`)
- Two chunks in a wave turn out to share a file, a contract or an ordering assumption
- A wave gate fails though every chunk passed alone, and one pass does not explain it
- Two chunks changed the same behaviour in different directions
- Anything that leaves the machine: push, PR, ticket writes, deploys, messages. The two
  exceptions, ticket sync (`references/ticket-sync.md`) and pushing agreed fixes to the PR
  (`references/after-pr.md`), run only if the person said yes for this run; autopilot never says
  yes to either. After the PR opens, a hard stop stays a hard stop

If hard stops are firing often, the task was not routine and this was the wrong mode. Say that
plainly.

## Handover shape

Write this into the run file. In chat, say the same in plain words, shortest first.

```
RAN            Understand → Pick → Split → Code
DECISION LOG   one entry per gate opened
STOPPED AT     Accept — needs a person holding a device
TEST SCRIPT    build · path · before · after · setup · watch
OPEN QUESTIONS anything a hard stop parked
UNDO           how to reverse the whole run
```
