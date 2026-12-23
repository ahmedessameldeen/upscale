# Parallel work

One orchestrator, several agents, one wave at a time.

Parallelism buys **wall-clock time**. It does not buy tokens — three agents reading the same
repo cost roughly three times one agent reading it — and it does not buy quality. What it costs
is a dependency graph you have to get right, a join step, and a new class of bug that only
appears when two correct changes meet. Everything below exists to keep that cost smaller than
the time saved.

## The rule that makes it work

**The orchestrator does not hold a chunk.**

While agents are running it writes no code. It stays free to read diffs as they land, arbitrate
a collision, and re-plan the next wave. An orchestrator that is also implementing cannot
referee a conflict it created, and will not notice a wave going wrong until it comes up for
air.

## Where parallelism applies

| Stage | What runs in parallel | What stays serial |
|---|---|---|
| Understand | Read-only agents on separate sources — the code path, prior art, the design, the numbers | Agreeing the problem. The gate. |
| Pick | One agent costs each candidate approach | The recommendation, and the choice |
| Split | Nothing. This stage *designs* the parallelism | All of it |
| Code | Implementers, one wave at a time, one chunk each; then the code reviewers, each alone | The join, the wave review, the gate, the fix loop |
| Accept | Automated gates — linter, formatter, suites, coverage | The human exercising it. Always. |
| Launch | Nothing | All of it. One writer to the remote. |

Read-only fan-out is nearly free of risk: agents that only read cannot collide. Fan-out at
Understand costs tokens and returns breadth, and it is the cheapest parallelism in the flow.
Everything dangerous is in the Code stage.

## The chunk graph — built at Split

The chunk list stops being a list and becomes a graph. For each chunk record what it touches
and what it needs.

```
CHUNK   id · name
FILES   the exact paths it may write to
NEEDS   chunk ids that must land first, and why
GATE    the command that proves this chunk alone
CRITERIA written acceptance criteria
```

Two chunks may run in the same wave only if **all four** hold:

1. **Disjoint files.** No path appears in both. Not "unlikely to conflict" — disjoint.
2. **No shared contract.** Neither changes a signature, schema, wire format, resource name or
   config key that the other reads or writes.
3. **Independent gates.** Each chunk's gate command passes with only that chunk applied.
4. **No ordering assumption.** Neither brief says "after the other one".

If you cannot say all four out loud, the chunks are sequential. Assume sequential until proven
otherwise — a wrong guess here is a merge conflict at best and a silent behaviour bug at worst.

## Waves

A wave is a set of chunks that run at the same time and join together.

- **Wave 0 runs alone.** The riskiest chunk, and the one that defines a contract others depend
  on, goes first and by itself. The old rule — riskiest chunk first — survives parallelism by
  becoming the rule that the riskiest chunk never shares a wave.
- **Cap the width at three or four**, or at the person's `implementer.count` if lower
  (`config.md`). Beyond that the join review is what fails, not the code.
- **Never split one file across a wave**, even by function. Two agents in one file is a
  conflict with extra steps.
- **A wave is not a deadline.** If one chunk comes back wrong, the wave does not proceed
  because the others are done.

```
       ┌── chunk A ──┐
wave ──┼── chunk B ──┼── join ── wave gate ── next wave
       └── chunk C ──┘
            ▲
     each in its own worktree
     each runs its own gate first
```

## Isolation — a worktree per chunk

Each implementer gets its own checkout off the same repository, so agents cannot see or
overwrite each other's work in progress, and each chunk's gate runs against that chunk alone.

```
git worktree add ../wt-<run>-<chunk> -b <run>/<chunk>
```

Rules for the tree:

- The implementer works **only** inside its own worktree and touches only its listed files.
- Its gate command runs **inside that worktree**. A gate that passed somewhere else proves
  nothing about this chunk.
- The implementer does not merge, rebase, pull, commit to shared branches, or push. It reports
  a diff and a gate result.
- The orchestrator removes the worktree after the join: `git worktree remove` — leftover trees
  are how a later wave ends up building against a stale tree.

Where worktrees are not available — an agent in its own sandbox, a container, a separate
checkout — the requirement is unchanged: **one writable tree per agent, and the chunk's gate
runs in it.** A shared checkout with a file split is not isolation; it is a convention that
holds until one agent runs a formatter.

## The join

The join is the step that parallelism adds to the flow, and the step people skip.

1. **Integrate in a fixed order** — the order recorded in the graph, not the order the agents
   happened to finish in. Same order every time, so a failure is reproducible.
2. **Review each chunk's diff against its own criteria**, separately. Never review the combined
   diff as one change: that is how four chunks get the scrutiny of one.
3. **Run the wave gate** — the full suite against everything integrated, first-hand.
4. **Look for collisions the tests cannot see** (below).
5. **Write the wave into the run file** — chunks, who did what, gate results, collisions found.

If the wave gate fails, you already know each chunk passed alone, so the failure is in the
interaction. Say which two chunks, not "the wave is red".

## Collisions — four kinds, in rising order of nastiness

| Kind | What it looks like | Caught by |
|---|---|---|
| **Textual** | Two agents edited the same lines | Git, immediately |
| **Semantic** | No file overlap; both changed behaviour that has to agree — two call sites of one contract, two migrations, two cache keys | Only the wave gate, or nothing |
| **Duplicate invention** | Both wrote the same helper with different names | Only a human reading both diffs |
| **Contract drift** | One chunk widened an interface the other narrowed, and both gates passed | Usually production |

Textual collisions are the harmless ones — they are loud. Plan against the other three: that is
what rules 2 and 3 of the wave test are for. At every join, ask explicitly: *did any two chunks
change the same behaviour, invent the same thing, or move the same contract in different
directions?*

## Context parity, at scale

Every implementer in a wave gets the same material pasted in — ticket text, defect detail,
design spec, decisions already made. In addition, each one gets:

- **The relevant slice of the run file**: the chosen approach, the target, and the decisions
  from earlier waves. Without it, wave 2 re-litigates what wave 1 settled.
- **A named list of what other chunks in this wave are doing**, in one line each, and an
  explicit instruction not to touch them. An agent that knows a sibling is adding a helper will
  not add its own.

Agents never read each other's sessions. The run file is the only shared memory, and the
orchestrator is the only writer to it.

## Which model does which work

Choose a tier for each chunk, in serial runs too. Tools name their models differently; map
the three tiers to what exists. `config.md` says where the person or team names them, and when
one implementer model replaces the tiers.

| Work | Tier |
|---|---|
| Planning, briefing, reviewing | strong |
| Normal code | standard |
| Renames, moves, simple tests, text changes | light |
| Payments, login, personal data, migrations, concurrency | strong |

- Choose the tier per chunk at Split. Show it in the plan the person approves.
- In doubt between two tiers, take the higher one.
- High-risk work never goes to light, unless the person picks that model for that chunk when asked
  (`config.md`).
- The first failed check on light or standard: retry once, one tier up, with the failure in
  the brief. A second failure still means the plan was wrong. Go back to Split.
- The agent that wrote a chunk never reviews it when another agent is available. The code review
  never uses an agent that wrote any of the code (`stages.md`).
- A cheaper tier never lowers the check. Same criteria, same gate, run first-hand.
- If the tool cannot choose a model, or no tiers are named, use what is there and say so.
  Never claim a saving.
- Never switch to a model billed separately without asking.

## Hard stops — parallel-specific

Stop and put it to the person when:

- Two chunks in a wave turn out to share a file, a contract or an ordering assumption. The
  graph was wrong; re-plan rather than patch.
- The wave gate fails but every chunk passed alone, and the cause is not obvious in one pass.
- Two chunks changed the same behaviour in different directions.
- A chunk fails twice — unchanged from the serial rule, and it stops the whole wave.
- An agent worked outside its file list. Discard the diff and re-brief; do not cherry-pick the
  good parts out of a brief that was not followed.

## When not to parallelise

| Parallelise | Keep it serial |
|---|---|
| Three or more chunks with genuinely disjoint files | Two chunks — the graph and join cost more than the wait |
| A mechanical change across independent modules | Anything in one tangled file or one class |
| Adding cases behind an already-settled contract | Work that defines a contract as it goes |
| Test coverage across separate suites | Exploratory work where the plan changes as you learn |

**If you are not sure the chunks are independent, they are not.** The flow is built on returns
being cheap, and a bad wave is the one return that is not: it costs four agent runs, a broken
integration and the time to work out which chunk lied.
