# The six stages, and Evaluate

Who drives, what happens, and what has to be true before the next stage starts. Read the
section for the stage you are entering. Do not read ahead.

Ticket sync, if on, also updates when the work is blocked or goes back a step (`ticket-sync.md`).
When a run stops or is aborted, offer feedback on UPSCALE if any was noted (`feedback.md`).

## Tracks

At the very start, propose one track with a one-line reason. The person confirms before work
continues. Risk scoring at Understand can force a higher track. A track may be raised whenever
new facts appear; state why and re-gate. Never lower it silently.

| Track | Use | Gates |
|---|---|---|
| **Quick** | Tiny, Low-risk work: roughly one file / a few dozen lines, with no new behaviour (a text or colour fix is fine). | One short message combines problem, approach, and plan for one gate; then Code with its code review, a human Accept (which may be light), and Launch. No commit, push, PR, or ticket write without the person. |
| **Standard** | Normal work. | The six stages below. |
| **Deep** | High risk, or raised by the person. | Six stages plus required pre-mortem, two code reviewers, and flag-guarded rollout by default. The checks are the same. |

Readiness runs before any planning. Use `readiness.md`. High risk forces Deep; Medium
risk cannot be Quick. Quick is allowed only when all its conditions hold.

## Quick

Quick is for tiny, Low-risk work with no new behaviour (a text or colour fix is fine). It keeps the readiness check,
risk score, short run file, `THIS PR WILL NEED` block, and a human check at Accept. Do not run
separate Understand, Pick, or Split gates. Combine them in one gate message with these
points. With ponytail on (`config.md`), first ask "does this already exist in the repo?" before
writing the combined plan. Write the shape into the run file; in chat send one short plain message
(`chat.md`):

```
PROBLEM      one line · baseline number or "none — quick fix"
UNDERSTOOD   play-back agreed · open questions, if any
READINESS    verdict · result of the check
RISK         Low · reasons
SKILL        only when one matched: its question (`skills.md`)
APPROACH     one line · why
FILES        expected paths
CHECK        human script · automated gate
PR NEEDS     base · approvals · checks · signing · template · labels
GATE         ready to implement → waiting
```

Write the short run file with its track, readiness, problem, baseline, risk, approach, files,
check, PR needs, and gates. Quick has no TRACE table; record one acceptance line instead. Skip
the pre-mortem. The code review still runs, with one reviewer. File no follow-up unless a metric
exists. Ticket sync, if on: the combined gate counts as Understand and Split approved.

Quick has no separate Code approval. During Code, run the touched module's tests; the code review
runs on that. Run the full suite once, after the review's fixes and before Accept. The review
result and how to open the diff are shown with the Accept request, and the person reads the diff
before accepting.

---

## U — Understand

**Driven by:** person + orchestrator

- Propose a track first, with one-line reason; get the person's confirmation.
- Run the readiness check before planning. Record the table and verdict; NOT READY stops the run.

### Understand the ticket together

Before any planning, the agent and the person make sure they read the ticket the same way.
This is a conversation, not a form. Take as many rounds as it needs; this is the cheapest place
to catch a misunderstanding.

1. **Play it back.** In plain words of its own, not copied from the ticket, the agent says
   this in a short plain message (`chat.md`) and records it in the run file as:

```
WHAT         what the ticket asks for, in one or two lines
WHY          who has the problem and why it matters
DONE WHEN    how we will know it is done, in the agent's own words
NOT DOING    what is out of scope
GUESSES      each thing the agent is assuming, marked as a guess
```

2. **Ask.** The agent asks the person a few questions at a time, most important first. Each
   question carries the agent's best guess, so the person can answer "yes" or correct it.
3. **Sort the open points.** What the person can answer now is recorded. What only the ticket
   author, designer, PM or QA can answer becomes a readiness question for them, drafted and
   posted only after the person approves the exact text.
4. **Agree.** Repeat until the person says the play-back is right. The corrected play-back is
   the problem statement for the rest of the run.

On Quick, the play-back is short (WHAT and DONE WHEN at least) and sits in the combined message.

- Read repo guidance before UPSCALE defaults: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`,
  `.github/copilot-instructions.md`, `CONTRIBUTING.md`, and the PR template when present. Follow
  it. The repo wins over UPSCALE defaults except for `safety.md`.
- Read `.upscale/team-profile.md` or a team skill if present. Ask for absent profile details only when this stage needs them.
- Read matching lessons using the team profile location or `docs/upscale-lessons.md`; flag expired
  review dates as possibly stale.
- Score risk with `risk.md` and give the reasons. Confirm it again at Pick.
- Read the primary record, not a summary — the ticket *and its comments*, the defect and its
  occurrences, the PR and its inline comments, the design and its tokens.
- After reading the ticket, match the skills that fit it. Ask each match as its own question;
  once agreed, load it and list its rules (`skills.md`).
- For a bug, plan the "before" proof now, while it can still be reproduced (`evidence.md`).
- Once the ticket is known and the person can write to it, offer ticket sync once (`ticket-sync.md`).
- **Get the number.** How many people hit this, how often, since when, on what versions.
  Record the metric, the *exact query*, the value, the date and the release. A query that may
  cost money: `safety.md`.
- Which number depends on what kind of work this is:

```
Fixing something that exists   → the trailing number, measured before
Building something new        → the leading number, defined before, measured after
Neither applies                → say what you will watch, and what would make you regret it
```

  New work has numbers too; they are leading rather than trailing. Adoption of the new path,
  completion rate of the flow it sits in, time to first success, support contacts about the
  thing it replaces. "No baseline" is an honest answer for a fix. It is rarely the honest
  answer for a feature.
- The third line is not a formality. A change nobody can name a regret condition for is a
  change nobody can evaluate — better to surface that here than at the follow-up.
- Confirm the claim against the code. Reports often describe a symptom whose cause is
  elsewhere.
- Pull the design now, not at review time.
- Other agents read breadth cheaply — call sites, prior art, whether the stated cause fits the
  code. They get the ticket text too, and may push back on it.
- **Fan them out.** Read-only agents cannot collide, so this is the cheapest parallelism in the
  flow: one on the code path, one on prior art and neighbouring features, one on the design,
  one on the numbers. They return findings; the orchestrator decides. See `parallel.md`.

**Abort conditions.** Say it and stop if the ticket is already fixed, describes another
system's behaviour, or is not worth the cost.

> **GATE — Understand**
> The track is confirmed, the person agreed the play-back, each skill question is answered,
> readiness is READY or accepted READY WITH QUESTIONS, and the problem statement is agreed with a
> baseline number — or a reasoned "none available".

Answering some points does not agree the others. Before the gate, say what is still open (the
play-back, the size, a skill) and ask for it. One "yes" to the rest is enough.

Record the baseline in the shape given in `metrics.md` before stating this gate.
Ticket sync, if on: update the ticket once this gate opens (`ticket-sync.md`).

---

## P — Pick

**Driven by:** person + orchestrator

- **Skills first.** Before any work here, compare the skills on offer with `SKILLS` in the run
  file, for choosing an approach. A new match: ask the person and wait; do not use it before their
  yes. One marked "no" there: never use it, even if it fits. An agreed one: load it, and put its
  rules line in the gate message (`skills.md`).
- Confirm the risk level and track. Raise the track if needed, state why, and re-gate.
- Two or three real approaches — not one plus two strawmen. If there is genuinely one sensible
  way, say so.
- An agent can cost each approach in parallel. Require each to name the strongest argument
  *against* the option it costed, or you get three advocates and no comparison.
- Cost each on files touched, blast radius, data migration, reversibility, and fit with the
  existing code.
- Recommend one, with the reason. A survey with no recommendation pushes the orchestrator's
  job onto the person.
- **Name the target metric** — what should move, by how much, when to check, and what would
  say it did *not* work.
- For Standard with Medium risk, recommend a pre-mortem. Deep requires it after choosing the
  approach: “It is one month later and this change failed in production. What happened?” List up
  to three plausible stories, each with likelihood and how we would notice. Turn the strongest
  story into a test/manual check and a rollout WATCH item. Quick skips it.
- Choose the method deliberately: test-first, follow-the-neighbour, design-first, model-first,
  or measure-first.

**Method selection.**

| Method | Use when |
|---|---|
| Test-first | The bug is reproducible in a test, and the test is the specification |
| Follow-the-neighbour | A sibling feature already solves this shape of problem well |
| Design-first | The change is user-visible and a design frame exists |
| Model-first | The data shape is the hard part and the UI follows from it |
| Measure-first | Nobody yet knows where the cost actually is |

> **GATE — Pick**
> One approach chosen, the target metric and risk agreed, and required pre-mortem recorded. The
> rejected options are recorded too — that list ages well.

---

## S — Split

**Driven by:** orchestrator

- **Skills first.** Before any work here, compare the skills on offer with `SKILLS` in the run
  file, for planning. A new match: ask the person and wait; do not use it before their yes. One
  marked "no" there: never use it, even if it fits. An agreed one: load it, and put its rules line
  in the gate message (`skills.md`).
- Before naming or creating a branch, read the target branch rules without changing them:
  `gh api repos/{owner}/{repo}/rules/branches/<base-branch>`; if permitted, also
  `gh api repos/{owner}/{repo}/branches/<base-branch>/protection`. `{owner}` and `{repo}` are
  filled in automatically; the branch is not. Read CODEOWNERS for changed paths,
  required status checks, signed-commit rules, PR template, and branch naming from CONTRIBUTING or
  recent history. If a call is not permitted, say so and continue with what is known. Record the
  `THIS PR WILL NEED` block from `templates.md`.
- If signed commits are required, check now that this machine can sign (a signing key is set for
  the repo). If not, tell the person before Code starts, not at the push. Never change their git
  settings.
- Impact first — who calls this, what breaks. High risk goes to the person *before* anything
  is dispatched.
- Read the neighbouring code: how siblings wire dependencies, name things, and write their
  tests.
- List problems already in the code being touched. Each gets a verdict — fix now, file a
  ticket, or note. **Default is file a ticket**, so the change stays reviewable.
- Simplicity pass: fewer files? any abstraction used once? would the boring version work?
- Chunk it — three files or fewer each, its own gate command, written acceptance criteria,
  **riskiest chunk first**. An agreed skill's build stages become the chunks (`skills.md`).
- Choose the model for each chunk and show it in the plan: the implementer model set in
  `config.md`, or else a tier from "Which model does which work" in `parallel.md`. If
  `code_style` is ponytail, ask the "already exists?" question per chunk (`config.md`, Ponytail).
- **Build the chunk graph, not a list.** Record for each chunk the exact files it may write to
  and which chunks must land before it. Chunks may share a wave only if they have disjoint
  files, no shared contract, independently passing gates, and no ordering assumption between
  them — all four, said out loud. Assume sequential until proven otherwise. The riskiest chunk,
  and any chunk that defines a contract others depend on, runs **alone**. Full rules in
  `parallel.md`.
- **Permission pre-flight** (see `permissions.md`), so the Code stage runs without stopping.
- Decide now what the PR will show, by kind of change, and capture the "before" before any
  code changes (`evidence.md`).
- End with the TRACE table: each acceptance criterion maps to chunk(s) and a test or manual
  check. A criterion without both blocks the gate. Question any chunk with no criterion as scope
  creep or a missing criterion.

**Blast radius.** Also record the risk level from `risk.md`. High requires Deep. Name a domain
owner or two human approvals for High risk.

**More than one repo.** One run file, in the repo where the run started. Each chunk names its
repo. Each PR gets its own `THIS PR WILL NEED` block and `PR STATUS` line. A contract between
repos is its own chunk and lands first. Launch names the merge and release order. The side that
depends on the other stays behind a flag, or waits, until the other is live. The push yes is
asked per PR (`after-pr.md`).

**The cause is elsewhere.** The most common discovery at this stage is that the problem is not
where the ticket said it was. That is a return to **Understand**, not a quiet rewrite of the
problem statement — the baseline was recorded against the stated cause and may no longer be the
right number.

> **GATE — Split**
> The plan, TRACE table, `THIS PR WILL NEED` block, and permissions are approved and recorded.

Ticket sync, if on: update the ticket once this gate opens (`ticket-sync.md`).

---

## C — Code

**Driven by:** implementer, chunk by chunk

- **Skills first.** Before any work here, compare the skills on offer with `SKILLS` in the run
  file, for coding, testing and code review. A new match: ask the person and wait; do not use it
  before their yes. One marked "no" there: never use it, even if it fits. An agreed one: load it,
  and put its rules line in the gate message (`skills.md`).
- First create the work branch from the agreed base, named by the repo's rule (`THIS PR WILL
  NEED`).
- One chunk per brief, and the brief is self-contained — assume no memory of the repo. Use the
  brief template in `templates.md`. A brief without its Skill section is not sent.
- **Serial by default; parallel by plan.** Where the graph proved chunks independent, dispatch
  them as a wave — one implementer per chunk, each in its own worktree, each running its own
  gate there. Then join in the graph's order, review each diff against its own criteria, and
  run the wave gate. `parallel.md` has the wave rules; `/upscale-wave` runs one.
- **The orchestrator holds no chunk.** While agents are running it writes no code — it stays
  free to read diffs as they land, arbitrate a collision, and re-plan the next wave.
- Standing authorisation included, or the reply comes back as a design and the question "shall
  I proceed?". Split was the planning; the brief is the approval.
- Effort dialled per chunk, not per task: use the model and effort from `config.md`, or the tier
  chosen at Split (`parallel.md`, "Which model does which work"). Start no more
  implementers than `implementer.count`. With ponytail on, the brief says so (`config.md`).
- Each chunk's diff reviewed against that chunk's criteria, and its gate run first-hand, before
  the next begins.
- Findings get fixed *or defended*. When a defence is right, the finding is dropped — plainly.

**The chunk loop.**

```
 Write the brief ─► Implementer ─► Read the diff ─► Chunk gate ─► Next chunk
 criteria + rules   own sandbox    + run the gate    criteria      or the
 + source           own context    yourself          met?          stage gate
                         ▲               │
                         │            findings
                         │               ▼
                         └──────────  Argue it
                    same session       fix it, or defend it
                    2 rounds max
```

A hundred lines reviewed in four passes of twenty-five beats a hundred reviewed once — because
when chunk two is wrong, chunks three and four have not been built on top of it yet.

The implementer reading and typing in its own context is where the saving comes from — far
more than choosing a cheaper model. Two rounds caps any single disagreement; after that it goes
to the person with both positions, and nothing lands.

### Code review — the last step of Code

It runs once every chunk and wave is joined and the full suite is green (Quick: see Quick), before
the person tries the change. It is part of Code, not a new stage or approval. Every track gets it,
Quick too. It runs on this machine before the PR exists, posts nothing to the PR, and replaces
neither the repo's own review bot nor the people who review.

- **Who.** 1 reviewer; 2 for Medium/High risk or Deep. Each is an independent agent, never one
  that wrote the code. Strong model, high effort, unless `config.md` says otherwise. Two
  reviewers work alone, on different models when possible. If no independent agent can be
  started, say so; the person decides.
- **How.** Use an installed code review skill or command if the tool has one; the repo's own
  comes first. Name the one used. None installed: use the checklist below. Never install one.
  With two reviewers, one looks for bugs and missed acceptance criteria, the other for code
  quality. With a skill agreed, each reviewer also checks against its review checklist.
- **Input.** The ticket, acceptance criteria, TRACE table, diff, test evidence, and the brief's
  Skill section with the skill's review checklist. Never the plan reasoning. Read-only: a
  reviewer never edits.
- **Built-in checklist.**
  - Is every acceptance criterion met?
  - Did behaviour change that should not have?
  - Errors, cancellation and edge cases.
  - Private data in logs or analytics.
  - Tests that would pass without the change.
  - Duplicated or unneeded code.
  - Names and patterns that fit the repo.
- **Findings.** Each has a severity (must fix, should fix, minor), `file:line`, what goes wrong
  in which case, the smallest fix, and proven or suspected. The orchestrator checks each one
  against the code, merges duplicates, and drops wrong ones with a reason.
- **Fix loop.** Must-fix and should-fix go back to the implementer, with a test where behaviour
  changes. A should-fix may be declined only with a written reason. A minor one is fixed if it
  takes a line, otherwise listed. Then the full suite again, and a reviewer looks at the fixes
  only. At most 2 rounds. A must-fix still open after that goes to the person with both
  positions, and Code cannot be approved.
- **Show it.** Before the person approves Code, say in plain words (`chat.md`): what was found,
  fixed, declined and why, still open, and who reviewed with which skill. Also show how to open
  the full diff, and ask the person to read it before approving Code: the author answers for
  every line that is pushed. The full record goes in the run file as `CODE REVIEW` (`templates.md`).
- **Code changed after the person's hands-on check:** review that change the same way, run the
  suite again, and ask the person to retry what it touches.

An agent review never approves anything and never replaces the human reviewers on the pull
request.

> **GATE — Code**
> Every chunk green against its own criteria, every wave joined and its gate green, then the
> full suite. The code review is done, no must-fix is open, and the person saw its result and has
> read the diff. Two failures on one chunk means the plan was wrong — go back to Split, do not
> grind, and do not let the rest of the wave proceed because it happens to be finished.

Ticket sync, if on: update the ticket once this gate opens (`ticket-sync.md`).

---

## A — Accept

**Driven by:** person, then orchestrator

- **Skills first.** Before any work here, compare the skills on offer with `SKILLS` in the run
  file, for trying it by hand. A new match: ask the person and wait; do not use it before their
  yes. One marked "no" there: never use it, even if it fits. An agreed one: load it, and put its
  rules line in the gate message (`skills.md`).
- After the person's hands-on check, draft the ticket summary and separate QA test-steps
  comments for review. Follow the shapes in `templates.md`. Post them at Launch after approval.
- **A human exercises the change in a real environment before it ships.** Not a test suite
  standing in for a person — a person, on the real thing, from an exact script.

| What you build | "In your hands" means |
|---|---|
| Mobile / desktop app | The build on a device, from an exact script |
| Web front end | The change in a browser, on the states it affects |
| Backend service | A real request against a running instance, response inspected |
| Library / SDK | A consumer project built against it |
| Data pipeline / infra | A dry run on real-shaped data, output diffed against current |

- Naming the setup matters: some bugs are invisible without a specific device setting, feature
  flag, account state or data shape in place.
- UI work is compared against the design frame and its tokens — the numbers, not the vibe.
  Previews added for the states this change affects.
- **Capture the "after" proof here**, while the build is on a device and the state is set up,
  for the cases planned at Split. Check each picture for private data. See `evidence.md`.
- Then every gate, run first-hand: formatter, linter, the full suite, coverage.
  A tool that cannot run locally is *said* not to have run. These can run in parallel — they
  only read. The human part cannot, and never does.

**The manual test script handed to the person.**

```
BUILD     the exact command
PATH      how to reach the thing that changed
BEFORE    what it used to do
AFTER     what it should do now
SETUP     device settings, flags, accounts, data, network state
WATCH     the one thing most likely to be subtly wrong
```

- Code changed after the hands-on check goes through the code review again (Code, above).

Right code solving the wrong thing returns to **Pick**, not to Code.

> **GATE — Accept**
> A human exercised it in a real environment, every gate is green with first-hand evidence, any
> change made after the hands-on check was reviewed and retried, and the final diff is traceable
> to the plan.

Ticket sync, if on: update the ticket once this gate opens (`ticket-sync.md`).

---

## L — Launch

**Driven by:** orchestrator

- **Skills first.** Before any work here, compare the skills on offer with `SKILLS` in the run
  file, for the PR and docs. A new match: ask the person and wait; do not use it before their yes.
  One marked "no" there: never use it, even if it fits. An agreed one: load it, and put its rules
  line in the gate message (`skills.md`).
- Before opening the PR, re-read the same branch rules, protection if permitted, CODEOWNERS,
  required checks, signing, PR template, and branch naming. Say if calls are denied. Update the
  `THIS PR WILL NEED` block and confirm it against the actual diff.
- Re-check the final diff against TRACE before the Launch gate. Flag every untraceable change to
  the person.
- **Ask once.** One message with every exact text to approve: the PR text and pictures, the
  ticket summary and QA steps drafted at Accept, the follow-up ticket. Then one question; the
  person may approve all or some. Say if the PR opens as a draft or ready: follow the repo's
  habit; not clear, ask. Some checks do not run on a draft.
- **Findings first, PR second.** Say what the diff contains and what was left out, before
  creating anything. With ponytail on, include its `shortcut:` list (`config.md`).
- Stage files by name, never a bare add-all. Commit and push only when the person asks. Shared-
  tool writes require separate approval each time under `safety.md`. Its only exceptions are ticket
  sync and pushing agreed fixes to this PR's branch (`after-pr.md`).
- **Write the PR description that shows the result**: the PR body in `templates.md`, inside the
  repo's PR template, with the proof from `evidence.md`. Check an agreed skill's PR and docs rules
  against it before showing it. The person approves the exact text and pictures.
  A fix after opening that changes a result updates the description too, with the
  same approval (`after-pr.md`).
- Link back: the PR onto the ticket, and every adjacent finding marked TICKET during Split
  gets filed now.
- **Name the rollout.** For Medium/High user-visible changes, use a feature flag by default.
  Record the reason if shipping without one. Use the rollout block in `templates.md`.

The revert threshold is not the failure condition agreed at Pick. The failure condition asks
*did this work*. The threshold asks *is this actively hurting*.

- **File the follow-up when a metric exists** to re-run the baseline query once the release has
  real adoption. Quick without a metric has no follow-up ticket.
  It carries a **named owner** — a person, not a team — and its trigger is a **condition**
  rather than a date. Without it Evaluate never happens.

> **GATE — Launch**
> PR open with proof attached, linked to the ticket, the approvals it needs are named, and rollout
> named when needed. File a follow-up with an owner and trigger when a metric exists.

Ticket sync, if on: update the ticket when the PR is opened, and again when a look sees it
merged (`ticket-sync.md`). Once the PR is open, offer feedback on UPSCALE if any was noted
(`feedback.md`).

### Looking after the PR — the last part of Launch

Launch does not end when the PR opens. Until it is merged or closed, look after it: checks,
review comments, conflicts, and the merge. It is not a new stage or approval; the Launch gate
above is about opening the PR. Right after the PR opens, ask once whether fixes may be pushed to
this PR's branch without asking each time. Never merge, turn on auto-merge, or approve the PR.
Launch is done only when the PR is merged. Full rules in `after-pr.md`.

---

## E — Evaluate

**Driven by:** person + orchestrator, weeks after release, with `/upscale-check`

**A merged pull request is a claim, not evidence.** The evidence arrives weeks later, in the
data. This is the step almost every team skips. There is no gate: re-run the number recorded at
Understand. If it did not move, the work goes back to Understand with better data. Skip Evaluate
when there is no number to check.

Full detail in `metrics.md`. Ticket sync, if on for this run: update the comment with the result
(`ticket-sync.md`).
