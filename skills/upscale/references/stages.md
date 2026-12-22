# The six stages, and Evaluate

Who drives, what happens, and what has to be true before the next stage starts. Read the
section for the stage you are entering. Do not read ahead.

## Tracks

At the very start, propose one track with a one-line reason. The person confirms before work
continues. Risk scoring at Understand can force a higher track. A track may be raised whenever
new facts appear; state why and re-gate. Never lower it silently.

| Track | Use | Gates |
|---|---|---|
| **Quick** | Tiny, Low-risk work: roughly one file / a few dozen lines, with no extra user-visible behaviour. | One short message combines problem, approach, and plan for one gate; then Code, a human Accept (which may be light), and Launch. No commit, push, PR, or ticket write without the person. |
| **Standard** | Normal work. | The six stages below. |
| **Deep** | High risk, or raised by the person. | Six stages plus required pre-mortem, second-opinion review, and flag-guarded rollout by default. The checks are the same. |

Readiness runs before any planning. Use `readiness.md`. High risk forces Deep; Medium
risk cannot be Quick. Quick is allowed only when all its conditions hold.

## Quick

Quick is for tiny, Low-risk work with no extra visible behaviour. It keeps the readiness check,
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
APPROACH     one line · why
FILES        expected paths
CHECK        human script · automated gate
PR NEEDS     base · approvals · checks · signing · template · labels
GATE         ready to implement → waiting
```

Write the short run file with its track, readiness, problem, baseline, risk, approach, files,
check, PR needs, and gates. Quick has no TRACE table; record one acceptance line instead. Skip
pre-mortem and second opinion. File no follow-up unless a metric exists.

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
- **Get the number.** How many people hit this, how often, since when, on what versions.
  Record the metric, the *exact query*, the value, the date and the release.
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
> The track is confirmed, the person agreed the play-back, readiness is READY or accepted READY
> WITH QUESTIONS, and the problem statement is agreed with a baseline number — or a reasoned
> "none available".

Record the baseline in the shape given in `metrics.md` before stating this gate.

---

## P — Pick

**Driven by:** person + orchestrator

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

- Before naming or creating a branch, read the target branch rules without changing them:
  `gh api repos/{owner}/{repo}/rules/branches/<base-branch>`; if permitted, also
  `gh api repos/{owner}/{repo}/branches/<base-branch>/protection`. `{owner}` and `{repo}` are
  filled in automatically; the branch is not. Read CODEOWNERS for changed paths,
  required status checks, signed-commit rules, PR template, and branch naming from CONTRIBUTING or
  recent history. If a call is not permitted, say so and continue with what is known. Record the
  `THIS PR WILL NEED` block from `templates.md`.
- Impact first — who calls this, what breaks. High risk goes to the person *before* anything
  is dispatched.
- Read the neighbouring code: how siblings wire dependencies, name things, and write their
  tests.
- List problems already in the code being touched. Each gets a verdict — fix now, file a
  ticket, or note. **Default is file a ticket**, so the change stays reviewable.
- Simplicity pass: fewer files? any abstraction used once? would the boring version work?
- Chunk it — three files or fewer each, its own gate command, written acceptance criteria,
  **riskiest chunk first**.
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
- Decide now what the PR will show, and write the design doc.
- End with the TRACE table: each acceptance criterion maps to chunk(s) and a test or manual
  check. A criterion without both blocks the gate. Question any chunk with no criterion as scope
  creep or a missing criterion.

**Blast radius.** Also record the risk level from `risk.md`. High requires Deep. Name a domain
owner or two human approvals for High risk.

**The cause is elsewhere.** The most common discovery at this stage is that the problem is not
where the ticket said it was. That is a return to **Understand**, not a quiet rewrite of the
problem statement — the baseline was recorded against the stated cause and may no longer be the
right number.

> **GATE — Split**
> The plan, TRACE table, `THIS PR WILL NEED` block, and permissions are approved and recorded.

---

## C — Code

**Driven by:** implementer, chunk by chunk

- One chunk per brief, and the brief is self-contained — assume no memory of the repo. Use the
  brief template in `templates.md`.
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

> **GATE — Code**
> Every chunk green against its own criteria, every wave joined and its gate green, then the
> full suite. Two failures on one chunk means the plan was wrong — go back to Split, do
> not grind, and do not let the rest of the wave proceed because it happens to be finished.

---

## A — Accept

**Driven by:** person, then orchestrator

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
- **Capture the pictures here**, while the build is on a device and the state is set up. Launch
  needs them and reconstructing them later costs far more. See `evidence.md`.
- Then every gate, run first-hand: code review, formatter, linter, the full suite, coverage.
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

- After the person's hands-on check, required for Medium/High risk and Deep: get an independent
  second-opinion review, preferably from a different model family or a fresh agent context. Give
  it only the problem statement, acceptance criteria, TRACE table, diff, and test evidence. Never
  give it plan reasoning. Record ranked claims with evidence. This informs the human reviewer; it
  never approves the change. Existing two-round and two-agent debate rules apply. Optional for
  other runs. The reviewer's model, effort and count come from `config.md`.

Right code solving the wrong thing returns to **Pick**, not to Code.

> **GATE — Accept**
> A human exercised it in a real environment, every gate is green with first-hand evidence, any
> required second opinion is recorded, and the final diff is traceable to the plan.

---

## L — Launch

**Driven by:** orchestrator

- Before opening the PR, re-read the same branch rules, protection if permitted, CODEOWNERS,
  required checks, signing, PR template, and branch naming. Say if calls are denied. Update the
  `THIS PR WILL NEED` block and confirm it against the actual diff.
- Re-check the final diff against TRACE before the Launch gate. Flag every untraceable change to
  the person.
- Post the ticket summary and QA test-steps comment drafted at Accept, after approval of each exact
  text.
- **Findings first, PR second.** Say what the diff contains and what was left out, before
  creating anything. With ponytail on, include its `shortcut:` list (`config.md`).
- Stage files by name, never a bare add-all. Commit and push only when the person asks. Shared-
  tool writes require separate approval each time under `safety.md`.
- **Attach the proof** — before and after, side by side. For a fix, the "before" is the
  argument.
- PR body in simple English, one screen or less. Design notes in a collapsed section.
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
> PR open with proof attached, linked to the ticket, review requirements met, and rollout named
> when needed. File a follow-up with an owner and trigger when a metric exists.

---

## E — Evaluate

**Driven by:** person + orchestrator, weeks after release, with `/upscale-check`

**A merged pull request is a claim, not evidence.** The evidence arrives weeks later, in the
data. This is the step almost every team skips. There is no gate: re-run the number recorded at
Understand. If it did not move, the work goes back to Understand with better data. Skip Evaluate
when there is no number to check.

Full detail in `metrics.md`.
