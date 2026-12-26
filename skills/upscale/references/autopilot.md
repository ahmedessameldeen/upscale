# Autopilot

A mode for when the approving is the slow part, not the deciding.

**Autopilot flies the cruise, not the landing.** It opens the gates it can defend on its own,
takes its own recommended option, and keeps going — then hands back with a record of every
decision it made for you.

It does not remove the gates. It **batches** them: one review at the handover instead of several
conversations spread across a day. The quality bar does not move — every gate command still
runs, every diff still gets read, every finding still gets argued.

## What it covers

```
┌─ AUTOPILOT — GATES SELF-OPENED, EACH ONE LOGGED ─┐   ┌─ PERSON HAS THE CONTROLS ─┐
│       Understand ─► Pick ─► Split ─► Code        │──►│     Accept ─► Launch      │
└──────────────────────────────────────────────────┘   └───────────────────────────┘
                                          handover      needs a person   leaves the
                                                        holding a device machine —
                                                                         cannot be
                                                                         quietly undone
```

The two gates autopilot never opens are not policy choices. Accept needs a person holding a
device; Launch sends work somewhere it cannot be quietly retrieved from. Everything before them
is where the waiting actually lives.

## Hard stops — in every mode

Each is a case where guessing wrong is expensive and the person knows something the flow does
not. When one fires, say **which**, state what you **would have chosen**, and wait.

**About the problem**
No baseline number and the change alters behaviour · the evidence contradicts the ticket · an
abort condition fires — already fixed, not worth the cost, belongs to another system.

**About the gates**
Wait for the person to agree the play-back of the ticket, confirm the track and answer each
skill question; autopilot opens the rest. It never agrees a skill or skips a skill step itself.
A new skill match at a later stage stops it for that one question.
Stop on any readiness verdict other than READY, a
Medium or High risk score, or a raised track. State the reason and your recommendation.

**About the approach**
Two approaches score within a hair of each other · the change is one-way — a migration, a
stored format, data already on people's devices · it touches auth, payments, personal data,
deletion, release or signing · blast radius is HIGH or CRITICAL.

**About the work**
A chunk fails twice — a wrong plan does not improve by being retried harder · a finding is
still contested after two rounds · a code review must-fix is still open after two rounds · the change reaches into a submodule or generated code ·
permissions are needed that the pre-flight did not anticipate · a high-risk chunk, or one that
failed its check, needs a model choice (`config.md`).

**Always**
Anything that leaves the machine: push, pull request, ticket writes, deploys, messages.
Autopilot never pre-approves shared-tool writes; each write needs the exact text shown and the
person’s approval. The two exceptions, ticket sync (`ticket-sync.md`) and pushing agreed fixes
to the PR (`after-pr.md`), run only if this run has the person's own yes. Autopilot never says
yes to either. After the PR opens, a hard stop stays a hard stop.

## The decision log

What makes autopilot reviewable rather than merely fast. Every gate it opens on your behalf
gets one entry.

```
GATE        which gate, and when
CHOSE       what it picked
BECAUSE     the reason, one line
REJECTED    what it did not pick, and why
CONFIDENCE  high | medium — anything lower is a hard stop, not a log entry
UNDO        how to reverse this if you disagree
```

**A gate opened without an entry was skipped, not automated.**

Entries go into the run file in full, not only into the conversation. A decision log that
disappears with the session cannot be reviewed, which defeats the point of logging it. At the
handover, the chat gets one plain line per decision (`chat.md`) and names the file. It also gives
the code review result and how to open the full diff: on autopilot this is where the person sees
the result and reads the diff, before trying the change (`stages.md`).

## When to use it

| Good fit | Poor fit |
|---|---|
| A well-specified bug with a clear reproduction and a real number behind it. A mechanical refactor with strong coverage. A dependency bump. Anything where you would have approved the obvious plan anyway. | Anything where the requirement is genuinely uncertain, where you would want to argue about the approach, or where being wrong is expensive to unwind. Those are the tasks the gates exist for. |

Said plainly: autopilot is a bet that the recommended option is right. It pays off on routine
work and costs a whole run on ambiguous work. The hard-stop list is what keeps the bet small —
**if it is firing often, the task was not routine and the mode was the wrong choice.**
