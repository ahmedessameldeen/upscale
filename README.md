# The UPSCALE Flow

**A working agreement for shipping software with agents.**

Seven steps from a **measured problem** to a **verified fix**: six stages, then Evaluate, a check
after release. Each of the six ends at a gate that a person opens. Work does not move forward because it feels finished —
it moves forward because the gate opened.

**U**nderstand · **P**ick · **S**plit · **C**ode · **A**ccept · **L**aunch · **E**valuate

Upscaling turns a blurry photo into a sharp one. This does the same for a ticket: an unclear
ticket goes in, a finished change comes out.

*Evaluate* is the check weeks after release. It has no gate: `/upscale-check` re-runs the number
recorded at Understand, and the work comes back there if the number did not move.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/upscale-flow-dark.svg">
    <img src="docs/assets/upscale-flow-light.svg" width="100%"
         alt="The UPSCALE flow. Seven steps left to right — Understand, Pick, Split, Code, Accept, Launch, Evaluate — with the first six ending at a gate a person opens. Evaluate checks weeks after release. Dashed arrows return work to an earlier stage: Split to Understand when the cause is elsewhere, Code to Split when a chunk fails twice, Accept to Pick when the code is right but solves the wrong thing. A solid path returns from Evaluate to Understand when the number did not move.">
  </picture>
</p>

**How to read it.** Work moves left to right, and only when the amber gate under each stage has
been opened by a person. Dashed arrows are work coming back to an earlier stage — normal, not a
failure — and every one of them lands on the cheap side, which is why the flow spends its
conversation early. The solid arrow is Evaluate: weeks after Launch, the same query runs
again to find out whether the number actually moved.

📖 **[Read the full flow →](https://ahmedessameldeen.github.io/upscale/)**

---

## Three things hold it up

- **A fix is finished when the number moves, not when it merges.**
- **A person opens every gate** — or reviews them in one batch, on autopilot.
- **Agents write the code. Nothing leaves the machine without a person.**

## Install

In Claude Code or Cowork:

```
/plugin marketplace add ahmedessameldeen/upscale
/plugin install upscale-flow@upscale
```

That's it. The skill loads itself when it is relevant; the commands are available immediately.

## What you get

### Commands

| Command | What it does |
|---|---|
| `/upscale <ticket> [quick\|standard\|deep]` | Propose a track, then run the flow from the beginning, stopping at every gate. This is the skill itself |
| `/upscale-stage <name> [track]` | Enter mid-flow at a named stage, for work already in progress |
| `/upscale-ready <ticket>` | Check whether a ticket is ready; does not start planning |
| `/upscale-status [ticket]` | Show the progress board — stage, what is done, what is left, what needs you; read-only |
| `/upscale-autopilot <ticket>` | Self-open and log the first four gates, hand back at Accept |
| `/upscale-preflight` | Clear the permissions the Code stage needs — while leaving the sharp ones prompting |
| `/upscale-config [implementer\|reviewer <model> <effort> x<count>] [ticket_sync on\|off] [skill <name> for <kind of ticket>] [save]` | Show or set the model, effort and number of agents that write and review the code, ticket sync, and which skill to use for a kind of ticket, for this session; `save` keeps them as a personal default |
| `/upscale-brief <chunk>` | Write a self-contained implementer brief for one chunk |
| `/upscale-wave [n]` | Dispatch a wave of independent chunks to several agents, then join and gate them |
| `/upscale-check <ticket>` | Evaluate — re-run the baseline query and find out if the number moved |
| `/upscale-feedback [what should be better]` | Draft feedback on UPSCALE itself and, after your yes, file it as an issue in this repo |

### Skill

`upscale` loads on its own when you pick up a bug, plan an approach, break work into chunks,
brief another agent, or ask whether something is ready to ship. It carries stage references, read on entry to the stage that needs them rather than all at once (`chat.md`, how the agent talks to you, is read at the start of every run):

`chat.md` · `stages.md` · `readiness.md` · `risk.md` · `safety.md` · `team-profile.md` · `lessons.md` ·
`metrics.md` · `parallel.md` · `autopilot.md` · `permissions.md` · `evidence.md` · `progress.md` ·
`templates.md` · `config.md` · `ticket-sync.md` · `after-pr.md` · `skills.md` · `feedback.md`

Each chunk gets a model tier — strong, standard or light — chosen at Split and shown in
the plan you approve. A cheaper tier never lowers the check. For a session you can instead set
one implementer and reviewer model, effort and count with `/upscale-config`; see `config.md`.
Optional: `code_style: ponytail` asks for the smallest complete change, using the separate MIT
[ponytail](https://github.com/DietrichGebert/ponytail) skill when it is installed.

## Tracks

At the start, UPSCALE proposes Quick, Standard, or Deep with a one-line reason. A person confirms.
Quick is for tiny, low-risk fixes with no new behaviour (a text or colour fix is fine). Standard uses all six stages.
Deep adds a pre-mortem, a second code reviewer, and flag-guarded rollout. A track can be raised
when new facts appear; it is never lowered silently.

## Code review before you try it

Every run ends Code with an independent code review, before you try the change. One reviewer
agent by default, two for Medium/High risk or Deep, never one that wrote the code. It uses your
installed code review skill if there is one, or a built-in checklist. Findings are checked and
fixed in at most two rounds, then shown to you with the diff to read before you approve Code. It never approves
anything and never replaces the human reviewers on the pull request. Rules in `stages.md`.

## Ticket sync

With one yes per run, UPSCALE keeps the ticket up to date as the work moves: one progress
comment it edits in place, status moves you agreed, and the PR link. Nothing else on the ticket
changes without asking. Set it with `/upscale-config ticket_sync on|off`; see `ticket-sync.md`.

## Feedback on UPSCALE

When UPSCALE itself gets in the way, the agent notes it and, once per run, offers a short draft
with nothing from your work in it. After your yes it files it as an issue in this repo, under your
own GitHub account; `/upscale-feedback` works at any time, and `defaults.feedback: off` stops the offer.

## Use it with Cursor or Codex

The skill is available in `.agents/skills/upscale`, so tools that read `.agents/skills/` can load
it. In tools without slash commands, say “run UPSCALE on <ticket>” or “UPSCALE readiness check on
<ticket>”. The same gates and safety rules apply.

## Add your team's profile

Commit a completed copy of `skills/upscale/references/team-profile.md` as
`.upscale/team-profile.md` in your repo, or ship it in your team skill library. UPSCALE reads the
profile when present and asks only for details needed by the current stage when it is absent.

## What's new in 2.1

- An independent code review at the end of Code, on every run, before you try the change. It
  replaces the review that used to come after your test at Accept.
- Ticket sync: one yes per run keeps the ticket's progress comment, status and PR link up to date.
- Launch now looks after the PR until it is merged: checks, review comments, conflicts. It never
  merges. With your yes, it pushes agreed fixes to that PR's branch. See `after-pr.md`.
- PR descriptions show the result: a before/after table of what was really checked, and
  screenshots side by side for UI changes. See `evidence.md`.
- Your team's own skills are used at the steps they fit, once you agree, inside UPSCALE's
  approvals and safety rules. Say "use <skill>" or "don't use <skill>" at any time, or set one for a kind of ticket
  with `/upscale-config skill <name> for <kind of ticket>`. See `skills.md`.

## What's new in 2.0

- A new name, UPSCALE, with clearer step names.
- Three confirmed work tracks, a ticket readiness check, and risk scoring.
- Repo and team guidance, cross-tool skill use, and rules for untrusted input and shared writes.
- Read-only branch/reviewer requirements and separate plain-language ticket and QA handoffs.
- Traceability from acceptance criteria through chunks to checks; final diff is checked against it.
- Required pre-mortems at the specified risk levels.
- Flag-guarded staged rollout, team lessons, and a per-run cost summary.

## The six gates

| Stage | Who drives | Gate |
|---|---|---|
| **Understand** | person + orchestrator | The problem is agreed, and it carries a number — trailing for a fix, leading for new work |
| **Pick** | person + orchestrator | One approach chosen and the target metric agreed |
| **Split** | orchestrator | The plan is approved and the permissions are cleared |
| **Code** | implementer, chunk by chunk | Every chunk meets its criteria, then the full suite, then an independent code review |
| **Accept** | person, then orchestrator | A human exercised it in a real environment, all gates green from runs you performed yourself |
| **Launch** | orchestrator | PR with proof, rollout and revert threshold named, follow-up filed with an owner |

Evaluate has no gate. It is a check, run weeks later with `/upscale-check`.

Every return path starts on the expensive side of the flow and lands on the cheap side. That is
the argument for spending real time in Understand and Pick: those two stages cost messages,
and the stages they protect cost days.

## Evaluate: did it work?

A merged pull request is a claim, not evidence. The evidence arrives weeks later, in the data.
This is the step almost every team skips. It is the E in UPSCALE.

```
BASELINE  recorded at Understand
  metric      crash-free sessions on the checkout screen
  query       <the exact query — it has to be re-runnable>
  value       97.1%
  date        2026-09-01
  version     12.3

TARGET    agreed at Pick
  target      above 99.5%
  check at    12.4, once adoption passes 40%
  failure     still below 98%, or crashes move to another screen

FOLLOW-UP filed at Launch
  claim       what this change was supposed to fix
  owner       a named person, not a team
  trigger     a condition — adoption threshold, error volume, a release tag
  links       the PR, the original ticket, the defect
  if not met  who to tell, and what the next move is
```

A follow-up that was never run is itself a finding. Report it as one — a flow that quietly
drops its own Evaluate step is worse than one that never promised it.

Then `/upscale-check` re-runs the identical query. Three outcomes, all useful: it moved, it did
not move, or it moved and something else got worse.

## The run file

Everything the early stages produce — the baseline, the rejected options, the target, the
failure condition, the chunk list, which gates opened — lives in a conversation unless it is
written down, and that conversation will not survive the weeks between Launch and the follow-up.

So each run keeps a file, updated at every gate:

```
PROBLEM · KIND · BASELINE · TARGET · CHOSEN · REJECTED · METHOD · BLAST
TRACK · READINESS · RISK · REPO RULES · TRACE · PREMORTEM · CODE REVIEW · COST
CHUNKS · GATES · EVIDENCE · ROLLOUT · FOLLOW-UP
```

A run survives a lost session, changes hands without re-deriving anything, and is evaluated weeks
later as a re-run of a recorded query rather than an archaeology exercise. The location is
negotiable; the existence is not.

## Works on more than mobile

The flow was written from mobile practice, but only the examples are mobile-shaped. The rule at
Accept is that **a human exercises the change in a real environment before it ships** — what that
means depends on what you build:

| What you build | "In your hands" means |
|---|---|
| Mobile / desktop app | The build on a device, from an exact script |
| Web front end | The change in a browser, on the states it affects |
| Backend service | A real request against a running instance, response inspected |
| Library / SDK | A consumer project built against it |
| Data pipeline / infra | A dry run on real-shaped data, output diffed against current |

## Working in parallel

One orchestrator, several agents, one wave at a time.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/upscale-wave-dark.svg">
    <img src="docs/assets/upscale-wave-light.svg" width="100%"
         alt="One wave of parallel chunks. The riskiest chunk runs alone in wave zero. Wave one dispatches three chunks at once, each in its own git worktree running its own gate. They join in the order the chunk graph records, each diff is reviewed against its own criteria, and the wave gate runs over everything integrated before the next wave starts. The orchestrator holds no chunk while agents are running.">
  </picture>
</p>

Parallelism buys **wall-clock time**. It does not buy tokens — three agents reading the same
repo cost about three times one agent reading it — and it does not buy quality. What it costs
is a dependency graph you have to get right, a join step, and a class of bug that only appears
where two correct changes meet.

**The orchestrator holds no chunk.** While agents are running it writes no code. One that is
also implementing cannot referee a collision it created, and will not notice a wave going wrong
until it comes up for air.

**Serial by default, parallel by plan.** Split stops producing a list and produces a
graph: for each chunk, the exact files it may write to and the chunks that must land first.
Two chunks share a wave only if all four of these hold, said out loud:

1. **Disjoint files** — no path in both, not "unlikely to conflict"
2. **No shared contract** — no signature, schema, wire format or config key one changes and the other reads
3. **Independent gates** — each chunk's gate passes with only that chunk applied
4. **No ordering assumption** — neither brief says "after the other one"

If you cannot say all four, they are sequential. The riskiest chunk, and any chunk that defines
a contract, runs alone. Width is capped at three or four — past that it is the join review that
fails, not the code.

**The join is the step people skip.** Integrate in the graph's order, review each diff against
its own criteria separately — never the combined diff as one change — run the wave gate
first-hand, then hunt the collisions tests cannot see:

| Kind | What it looks like | Caught by |
|---|---|---|
| Textual | Two agents edited the same lines | Git, immediately |
| Semantic | No file overlap; both changed behaviour that has to agree | Only the wave gate, or nothing |
| Duplicate invention | Both wrote the same helper under different names | Only a human reading both diffs |
| Contract drift | One widened an interface the other narrowed, both gates passed | Usually production |

**If you are not sure the chunks are independent, they are not.** The flow is built on returns
being cheap, and a bad wave is the one return that is not.

## Roles, not product names

Written so it survives a change of tooling. Map the roles onto whatever agents you actually
have; one agent can hold several. The only role that must never collapse into another is the
person — the gates exist to be opened by a human.

| Role | Does |
|---|---|
| Person | Opens every gate. Decides. Runs the app. |
| Orchestrator | Owns judgment. Plans, briefs, verifies, argues, lands. |
| Implementer | Writes code from a brief, in its own context. |
| Reviewer | Reviews the finished diff at the end of Code. Never edits, never approves. |
| Analyst | Pulls the numbers — errors, complaints, funnels, adoption. |

## Autopilot

For when the approving is the slow part, not the deciding. Autopilot flies the cruise, not the
landing: once you agree the play-back and the track, it opens the rest of the first four gates itself, logs every decision with a reason and an undo,
and hands back at Accept. Accept needs a person holding a device; Launch sends work somewhere it
cannot be quietly retrieved from.

**A gate opened without a decision-log entry was skipped, not automated.**

## Repository layout

```
.claude-plugin/        Claude Code plugin manifest and marketplace
.codex-plugin/         Codex plugin manifest
.agents/skills/upscale shared skill link for other agent tools
commands/              UPSCALE slash commands
skills/upscale/
  SKILL.md             the flow, tracks, roles, and rules
  references/          stage playbooks, read on entry
docs/index.html        the full illustrated spec (GitHub Pages)
docs/assets/           the README diagram, light and dark
```

## License

MIT — see [LICENSE](LICENSE). Lift it, rename it, change the stages. It is a working
agreement, not a standard.
