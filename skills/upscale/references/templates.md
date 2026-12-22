# Output shapes

Fixed shapes per stage. No prose padding, no restating what just happened.

These shapes are for the run file and for briefs to other agents. What the person sees in chat
follows `chat.md`: a short plain version, and where the full record is. Exact text to approve
and commands to run are always shown in full.

---

## The run file — written at every gate and whenever a chunk changes state

One file per unit of work, updated as each gate opens and whenever a chunk starts, finishes or
fails. Without it, everything the early stages produced lives only in a conversation that will
not survive the weeks between Launch and the follow-up. The progress board is read from it.

```
.upscale/<ticket-id>.md

TRACK       Quick | Standard | Deep · reason · person confirmed
CONFIG      implementer · reviewer · tiers · code_style · size · autopilot · chat, each set one
            with where it came from (`config.md`)
STATE       stage · chunk · waiting for · next · updated
READINESS   verdict · table · numbered questions · approval state
UNDERSTOOD  agreed play-back: what · why · done when · not doing · guesses · who agreed
PROBLEM     one line
KIND        fix | feature | replacement | refactor
BASELINE    metric / query / value / date / version — or "none, watching <x>"
EVIDENCE    primary records and before/after captures
SCOPE       affected users · versions · start date
RISK        Low | Medium | High · factor reasons
TARGET      target · check-when · failure condition · regret condition
CHOSEN      approach and reason
REJECTED    options not taken and why
METHOD      test-first | follow-the-neighbour | design-first | model-first | measure-first
PREMORTEM   stories · likelihood · detection · strongest story → check + WATCH
BLAST       LOW | MEDIUM | HIGH | CRITICAL
CHUNKS      files · tier · dependencies · gate · criteria · state
TRACE       acceptance criterion → chunk(s) → test/manual check
REPO RULES  THIS PR WILL NEED block below
PERMISSIONS tools with write access · network · secret names only · pre-flight result
WAVES       chunks together · join order · wave gates · collisions
GATES       which opened · when · by whom · autopilot reason
SECOND OPINION ranked findings · evidence · human review state
ROLLOUT     flag · staged exposure · kill switch · owner · cleanup ticket/removal condition · threshold · WATCH
FOLLOW-UP   ticket id · owner · trigger
COST        track · risk · stage wall time · gate wait · agents/models · rework rounds · reported tokens/credits or “not reported”
```

Three things fall out of it for free: a run survives a lost session, a second person or agent
can pick it up without re-deriving anything, and `/upscale-check` becomes a re-run of a recorded
query instead of an archaeology exercise.

The location is negotiable — a scratch directory, a gist, a ticket comment all work, and a
dotfile in the source tree is only one option. The existence is not negotiable. If the run file
is not being written, the flow is a conversation, not a process.

---

## Problem statement — end of Understand

```
PROBLEM     one sentence, in plain English
TRACK       Quick | Standard | Deep · reason · person confirmed
READINESS   verdict · table · questions · approval state
RISK        Low | Medium | High · factor reasons
KIND        fix | feature | replacement | refactor
CAUSE       confirmed against the code, or "claimed, unconfirmed"
BASELINE    trailing number for a fix · leading number for new work
            metric / query / value / date / version — or a reasoned "none, watching <x>"
SCOPE       who is affected, on what versions, since when
GATE        the problem statement is agreed → waiting
```

---

## Approach options — end of Pick

```
OPTION A    name
  cost      files touched · blast radius · migration · reversibility · fit
  for       …
  against   …
OPTION B    …
RECOMMEND   A, because …
TARGET      what moves, by how much, checked when, and what says it did NOT work
RISK        Low | Medium | High · factors · confirmed
PREMORTEM   required for Deep: stories · likelihood · detection · strongest story → check + WATCH
REGRET      what would make you wish you had not done this
METHOD      test-first | follow-the-neighbour | design-first | model-first | measure-first
GATE        approach · target · risk · required pre-mortem agreed → waiting
```

Record the rejected options in the ticket. That list ages well.

---

## Plan — end of Split

```
BLAST RADIUS   LOW | MEDIUM | HIGH | CRITICAL, and why
EXISTING ISSUES
  path:line    problem → FIX NOW | TICKET | NOTE      (default TICKET)
SIMPLICITY     fewer files? abstraction used once? would the boring version work?
CHUNK GRAPH
  1  name      files: <exact paths> · tier: <strong|standard|light> · needs: — · gate: <cmd> · criteria: …   (riskiest, alone)
  2  name      files: <exact paths> · tier: … · needs: 1 · gate: <cmd> · criteria: …
  3  name      files: <exact paths> · tier: … · needs: 1 · gate: <cmd> · criteria: …
TRACE
  criterion 1 → chunks 1, 2 → command / manual check
  criterion 2 → chunk 3 → command / manual check
  untraced criterion blocks; unclaimed chunk is questioned
THIS PR WILL NEED   base · branch · approvals/code owners · checks · signing · template · labels
WAVES
  wave 0     chunk 1, alone — riskiest, and it defines the contract
  wave 1     chunks 2, 3 — disjoint files · no shared contract · gates pass alone · no ordering
PERMISSIONS    see permissions.md pre-flight shape
PR WILL SHOW   the evidence decided now, not at Launch
GATE           plan · TRACE · THIS PR WILL NEED · permissions approved → waiting
```

---

## QUICK — one combined gate

```
PROBLEM      one line · baseline number or "none — quick fix"
UNDERSTOOD   play-back agreed · open questions, if any
READINESS    verdict · result
RISK         Low · reasons
APPROACH     one line · why
FILES        expected paths
CHECK        human script · automated gate
PR NEEDS     base · approvals · checks · signing · template · labels
GATE         ready to implement → waiting
```

The short run file records these fields, one acceptance line, the human check, and each gate.

## Implementer brief — one per chunk

Self-contained. Assume no memory of the repo. Paste the source material; do not link it.

```markdown
## Chunk N — <name>

### What to build
<one paragraph, plain English>

### Source material
<the ticket text, the defect detail, the design spec, decisions already made — pasted>

### Files
<the ≤3 files, with paths>

### Conventions to follow
<how the neighbouring code wires dependencies, names things, writes its tests —
 cited by path:line, not pasted wholesale>

### Acceptance criteria
- [ ] …
- [ ] …

### Gate command
<the exact command that must pass>

### Authorisation
You are authorised to make these changes now. Do not reply with a design and ask
whether to proceed — the plan is already approved. You may argue with the requirement
if the source material contradicts it; say so and stop rather than building the wrong
thing. Do not commit. Do not push.

### Effort
<the implementer model and effort set in `config.md`; if none, the tier from the plan: strong |
 standard | light — see `parallel.md`>

### Code style
<only when `code_style` is ponytail: see Ponytail in `config.md`>

### In a wave — add these two sections
<Only when this chunk is dispatched alongside others.>

**Your tree**: work only inside `<worktree path>`, only in the files listed above. Run the gate
in this tree. Do not merge, rebase, pull, commit to shared branches, or push.

**Running beside you**: <one line per sibling chunk — what it is doing and which files it owns.>
Do not touch those files, and do not add helpers those chunks are already adding.
```

---

## Wave report — after each join

```
WAVE        n · chunks dispatched
ISOLATION   one worktree per chunk · confirmed
PER CHUNK   id · criteria met | not met · its own gate, with real numbers
JOIN ORDER  the order integrated — the graph's order, not the finish order
WAVE GATE   the command, run first-hand · real numbers
COLLISIONS  textual | semantic | duplicate invention | contract drift — or none, checked
VERDICT     green → next wave · red → which two chunks interact, and what now
```

---

## Chunk review — after each diff

```
CHUNK       N — name
DIFF        read · files touched
GATE RUN    the command, run first-hand · the real numbers
CRITERIA    each one → met | not met
FINDINGS    claim + evidence → fixed | defended (and dropped) | contested (round 1 of 2)
VERDICT     green → next chunk · red → round 2 · red twice → back to Split
```

---

## PR body

One screen or less. Simple English. Design notes collapsed.

```markdown
## What this changes
<two or three sentences>

## Why
<the problem, with the baseline number>

## Proof
| Before | After |
|---|---|
| ![before](…) | ![after](…) |

## How it was verified
- <gate command> — <real numbers>
- Manual: <the script the person ran>

<details>
<summary>Design notes</summary>

<the trade-offs, the rejected options, the existing issues filed as tickets>

</details>

Review requirements: <base · approvals/code owners · checks · signing · template · labels>
Fixes #<ticket>
Follow-up: #<the check-the-number ticket>
```

---

## Follow-up ticket — filed at Launch

```
TITLE       Check: did <metric> move after <change>?
CLAIM       what this change was supposed to fix
OWNER       a named person — not a team, not "whoever picks it up"
QUERY       the exact re-runnable query from the baseline
BASELINE    value / date / version
TARGET      the agreed target, and the failure condition
TRIGGER     a condition, not a date — adoption passes <x>%, error volume, release tag
LINKS       the PR · the original ticket · the defect · the run file
IF NOT MET  who to tell, and what the next move is
```

A follow-up with no owner is a follow-up that will not be run, and one that was never run is
itself a finding — report it rather than letting it pass as silence.

---

## Rollout — decided at Launch, before the PR

For Medium/High user-visible changes, default to a feature flag, staged exposure, a kill switch
that needs no new release, a named owner, and a cleanup ticket with a removal condition. Mobile
flags are often the only fast kill switch. If shipping without a flag, write the reason in the run
file.

```
ROLLOUT     flag key · staged percentages · or unflagged with written reason
KILL        how it is turned off without a new release · owner
CLEANUP     ticket · owner · removal condition
THRESHOLD   the number that says revert now, not "wait for the follow-up"
WATCH       strongest pre-mortem story · signal · owner · duration
```

---

## Decision log entry — autopilot only

```
GATE        which gate, and when
CHOSE       what it picked
BECAUSE     the reason, one line
REJECTED    what it did not pick, and why
CONFIDENCE  high | medium
UNDO        how to reverse this if you disagree
```

## Branch rules — Split and Launch

At Split before naming or creating a branch, and again before opening the PR, read branch
rules without changing them. Use `gh api repos/{owner}/{repo}/rules/branches/<base-branch>` and, if
permitted, `gh api repos/{owner}/{repo}/branches/<base-branch>/protection`. `{owner}` and
`{repo}` are filled in automatically; the branch is not. Read CODEOWNERS for changed
paths, required checks, signing, PR template, and naming convention from CONTRIBUTING or recent
history. If a call is denied, say so and use what is known.

```text
THIS PR WILL NEED
BASE          <branch>
BRANCH        <name or naming rule>
APPROVALS     <count and code owners>
CHECKS        <required status checks>
SIGNING       <required | not known | not required>
TEMPLATE      <path or none>
LABELS        <required labels or none>
```

## Ticket summary comment — draft at Accept, post at Launch

Write 3–6 plain-language lines for a non-engineer. Get approval of the exact text before posting.
For a defect, use the three labels below. For a feature, state the user benefit and expected
outcome. Do not include code, paths, or class names.

```text
What was wrong: <user-visible problem>
Root cause: <plain explanation>
The fix: <what changed for the user>
```

## QA test-steps comment — draft at Accept, post at Launch

Keep this separate from the ticket summary. Get approval of its exact text before posting. Do not
include code, file paths, or class names.

```text
<First line: what QA will see, or “Nothing is visible; regression-only test.”>

BLOCKING PREREQUISITES
- Build/variant: <exact build>
- Feature flag (if any): <full key>; with the flag off, a pass proves nothing
- Account/role/region/test data: <exact setup>

STEPS
1. <action> → <expected result>
   <one block per acceptance criterion>
2. <for a defect, original reproduction steps> → <confirm it no longer happens>
3. <regression step for a touched flow> → <expected result>

PASS CRITERIA
- <all acceptance criteria and regression checks pass>

NOT A BUG
- <known, pre-existing, or out-of-scope behaviour>

ON FAILURE
- Attach <screenshot/log/build details that contain no secrets>
```

Optional draft cases use a neutral table. Ask QA for its test-management import template before
converting the draft.

**DRAFT FOR QA**

| Summary | Preconditions | Step | Data | Expected |
|---|---|---|---|---|
| <case> | <setup> | <action> | <safe data> | <result> |

## Second-opinion review — Accept

Required for Medium/High risk and Deep; optional otherwise. Give the independent reviewer only
the problem statement, acceptance criteria, TRACE table, diff, and test evidence. Do not include
plan reasoning. The output informs the human reviewer and never opens a gate.

```text
SECOND OPINION
1. <ranked claim> — Evidence: <specific diff or test evidence>
2. <ranked claim> — Evidence: <specific diff or test evidence>
VERDICT INPUT   findings for human review; not an approval
```
