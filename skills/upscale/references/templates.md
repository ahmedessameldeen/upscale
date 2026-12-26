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
CONFIG      implementer · reviewer · tiers · code_style · size · autopilot · chat · feedback · skills, each
            set one with where it came from (`config.md`)
STATE       stage · chunk · waiting for · next · updated
TICKET SYNC on | off · who said yes, when · status map · comment id · last sync and status seen ·
            text as posted · failed updates (`ticket-sync.md`)
READINESS   verdict · table · numbered questions · approval state
UNDERSTOOD  agreed play-back: what · why · done when · not doing · guesses · who agreed
PROBLEM     one line
KIND        fix | feature | replacement | refactor
BASELINE    metric / query / value / date / version — or "none, watching <x>"
EVIDENCE    primary records · proof planned by kind of change · before/after captures · private
            data checked (`evidence.md`)
SKILLS      skill · steps · from person | personal file | team file | tool | repo · agreed: who,
            when | no | waiting · loaded | not yet · its rules by step, each open | done |
            waiting | skipped | not needed, with the reason (`skills.md`)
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
REPO RULES  THIS PR WILL NEED block below, one per PR
PERMISSIONS tools with write access · network · secret names only · pre-flight result
WAVES       chunks together · join order · wave gates · collisions
GATES       which opened · when · by whom · autopilot reason
CODE REVIEW reviewers · skill used · findings · fixed · declined and why · open · rounds
ROLLOUT     flag · staged exposure · kill switch · owner · cleanup ticket/removal condition · threshold · WATCH
FOLLOW-UP   ticket id · owner · trigger
PR STATUS   link · last look · checks · comments: fixed, disagreed, asked, open · approvals still
            needed · conflicts · open | merged | closed and why · push fixes: yes (who, when) |
            ask each time · watched by <tool> | not watched · one per PR (`after-pr.md`)
COST        track · risk · stage wall time · gate wait · agents/models · rework rounds · reported tokens/credits or “not reported”
FEEDBACK    one line per gap in UPSCALE itself, with its step · offered: yes | no · sent: issue link | not sent (`feedback.md`)
```

Three things fall out of it for free: a run survives a lost session, a second person or agent
can pick it up without re-deriving anything, and `/upscale-check` becomes a re-run of a recorded
query instead of an archaeology exercise.

The location is negotiable, as long as it stays private: a scratch directory works, and a
dotfile in the source tree is only one option. The existence is not negotiable. If the run file
is not being written, the flow is a conversation, not a process.

The run file can hold ticket details, so it is not committed unless the team decides so. If
`.upscale/` is not ignored, offer to add these two lines to `.git/info/exclude` (local, does not
affect the team): `.upscale/*` and `!.upscale/team-profile.md`. Never stage a run file.

To hand a run over, send the run file. The colleague puts it in their `.upscale/` and runs
`/upscale <ticket>`. The yes for ticket sync or pushing is asked again (`ticket-sync.md`,
`after-pr.md`).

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
PR WILL SHOW   the proof by kind of change, decided now, and the "before" captured now (`evidence.md`)
GATE           plan · TRACE · THIS PR WILL NEED · permissions approved → waiting
```

---

## QUICK — one combined gate

```
PROBLEM      one line · baseline number or "none — quick fix"
UNDERSTOOD   play-back agreed · open questions, if any
READINESS    verdict · result
RISK         Low · reasons
SKILL        only when one matched: its question (`skills.md`)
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

### Skill
<always there, also for reviewers and fix rounds: the skill, how to load it if this agent can,
 and the rules this piece needs, quoted. No skill: "none". A line that says to start no other
 workflow excepts this skill (`skills.md`)>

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
SKILL       only with a skill: this piece's rules → done | open
FINDINGS    claim + evidence → fixed | defended (and dropped) | contested (round 1 of 2)
VERDICT     green → next chunk · red → round 2 · red twice → back to Split
```

---

## Code review — end of Code

Rules in `stages.md` (Code review). Give each reviewer only the ticket, acceptance criteria, TRACE
table, diff, test evidence, and the Skill section. Never the plan reasoning.

```text
CODE REVIEW
REVIEWERS   model/effort · skill used, or "built-in checklist" · focus: bugs and criteria | quality
            · with a skill: its checklist given, quoted | by path
1. MUST FIX | SHOULD FIX | MINOR — path:line — what goes wrong, in which case
   fix: <smallest fix> · proven | suspected → fixed | declined: <reason> | listed | dropped: <reason>
ROUNDS      n of 2 · suite after fixes: <command · real numbers>
OPEN        each must-fix still open, with both positions — or none
VERDICT     input for the orchestrator and the person; not an approval
```

---

## PR body

A PR that fixes or improves something shows its result. A reviewer with one minute must be able
to understand it, test it and decide. What proof to use, and how to get it, is in `evidence.md`.

### Limits

| Part | Limit |
|---|---|
| Opening | 2 sentences, about 40 words: what was wrong for the user, what happens now. No history, no code names. |
| Result | A table. Each cell at most about 8 plain words. No log keys or class names in cells. |
| Screenshots | What to show: `evidence.md`. Each caption at most 8 words. |
| What changed | 3 to 5 bullets, one line each, about 15 words, what is different now. At most two code names in the whole visible text. |
| How to test | At most 6 steps, one action each, with its expected result. Commands in a code block. |
| Checks | A table with two columns, Check and Result, with real numbers. At most 6 rows. Everything not checked goes in one last row, in plain words. |
| Good to know | At most 3 bullets, one line each. Only what changes how someone reviews or releases this. |
| Visible total | About 250 words, without the tables, commands, the collapsed part and the repo's checklist. |

- A part with nothing real to say is left out. No empty headings.
- Each fact is said once. If a table says it, the text does not.
- The collapsed part holds logs, stack traces, rejected options and baseline history.
- Side findings and other bugs are not in the PR at all. They stay in the run file and get their
  own ticket (Launch in `stages.md`).
- **Result** is always there: one row per case that was really checked, never an untested one.
- With a skill agreed, its PR and docs rules are checked against this text first (`skills.md`).
- Last pass, before showing it: read it as a reviewer with one minute. Cut every line that does
  not help them understand, test or decide. Count the words.
- The person approves the exact text and pictures before the PR is opened or edited. When a fix
  after opening changes a result, update the description too, with the same approval
  (`after-pr.md`).

````markdown
<Opening: what was wrong for the user, and what happens now.>

### Result

| Case | Before | After |
|---|---|---|
| <a case that was really checked> | <real outcome> | <real outcome> |

### Screenshots

| Before | After |
|---|---|
| <img src="…" width="250"> | <img src="…" width="250"> |
| <caption> | <caption> |

### What changed

- <by behaviour, not by file>

### How to test

1. <one action> → <expected result>

```sh
<command>
```

### Checks

| Check | Result |
|---|---|
| <command> | <real numbers> |
| Tried by hand | <where, which states> |
| Not checked | <what, plainly> |

### Good to know

- <only if needed>

<details>
<summary>More detail</summary>

<logs, stack traces, rejected options, baseline history>

</details>

Fixes #<ticket> · Follow-up: #<the check-the-number ticket>
````

### Example

````markdown
When delivery was free, the cart still showed a delivery fee of 0, which looked like a charge.
Now the fee line is hidden when delivery is free.

### Result

| Case | Before | After |
|---|---|---|
| Free delivery | Fee line shows 0 | No fee line |
| Paid delivery | Fee line shows the price | Same as before |
| Free delivery, right-to-left | Fee line shows 0 | No fee line |

### Screenshots

| Before | After |
|---|---|
| <img src="…" width="250"> | <img src="…" width="250"> |
| Free delivery: fee line shows 0 | Free delivery: no fee line |

### What changed

- The cart hides the delivery fee line when the fee is 0.
- The order total does not change; only the line is hidden.
- The "free" rule is in `FeeCalculator`, so the cart screen only reads it.
- New tests cover free, paid and missing fees.

### How to test

1. Open the cart with a free-delivery order → no fee line.
2. Change to a paid-delivery address → the fee line shows the price.
3. Switch the phone to a right-to-left language → still no fee line.
4. Run the cart tests below → all pass.

```sh
./gradlew :cart:test
```

### Checks

| Check | Result |
|---|---|
| Cart tests | 214 passed, 0 failed |
| Tried by hand | A real device, light and dark, right-to-left |
| Not checked | Tablet layout |

### Good to know

- No feature flag: it only hides a line, and totals do not change.

<details>
<summary>More detail</summary>

Rejected: showing "Free" instead of the line. The design asks for no line.

</details>

Fixes #123 · Follow-up: none, no metric to watch
````

### How it fits the repo's PR template

- **Title**: a title check or a written convention in the repo wins, then its template, then the
  default: what now happens for the user, in a few plain words.
- Keep the template's headings and order, and put these parts inside them. Optional fields that
  do not apply, such as a design link on a change with no design, are removed.
- Checklists stay, written as `- [x]` so they show as checkboxes. Tick only what was really done. Next to one that does not apply, add a short
  reason.
- Inside the description part, the order is: opening, Result, What changed, Good to know. Checks go
  at the end of the testing part. The collapsed part goes just before the checklist.
- Remove the template's hidden help comments. Leave out the closing "Fixes" line when the template
  already links the ticket.
- The template's image size is a hint: keep the picture's proportions.

---

## PR status — the short message after each look

Rules in `after-pr.md`. Plain words, a few lines. Exact text to approve is shown in full.

```text
PR #<n>: <x> of <y> checks pass. <failing check: caused by this change, fixing it | flaky, evidence below>
Comments: <n> fixed · <n> I disagree with, reason below · <n> need you
Still needs: <approvals> · Conflicts: <none | with base> · Not merged yet.
<Nobody is watching the PR until you ask again. | Watching with <tool>.>
<one clear ask, for example: Do you approve this reply to the reviewer? "<exact text>">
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
