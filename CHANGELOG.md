# Changelog

## 2.3.0

### Fixed

- **A matched skill is really used.** At Understand it is its own numbered question: which skill, why, which steps (all by default), what it adds. Silence is not a yes; the Understand gate waits for an answer. A skill the person set is said, not asked.
- **Answering some points does not agree the others.** Before the Understand gate, the agent says what is still open (play-back, size, skill) and asks for it.
- **Every step looks for skills that fit its own work**, not only Understand. A new match is asked once, before that step starts.
- Once agreed, the skill is loaded the tool's way, and again after a resume or a compacted conversation. Reading its text is not loading.
- Its rules for the ticket go in the run file, by step, each open, done, skipped or not needed. Skipping a whole step or deliverable of the skill needs the person's yes.
- Every brief has a Skill section, or "none". Reviewers also get the skill's review checklist.
- Every gate shows the skill's rules line and waits for its open rules. At Launch its PR and docs rules are checked against the PR text. The board shows whether the skill is waiting, agreed or loaded, and how many rules are done.
- Autopilot asks the skill question before it opens gates, and never agrees or skips a skill itself.

## 2.2.0

### Added

- **Feedback on UPSCALE itself.** While working, the agent notes where UPSCALE got in the way: an unclear rule, a step that added nothing, a failed command or missing tool. Once per run, after the PR opens or when the run stops, it offers a short draft with nothing from the person's work in it. After a yes, it files a GitHub issue in UPSCALE's own repo, or comments on an open one about the same problem. No `gh`: it gives the text to post. `/upscale-feedback` works at any time. New setting `defaults.feedback: ask | off`. Rules in `references/feedback.md`.

## 2.1.1

### Fixed

- **Commands loaded the wrong file, so the rules were not read.** The skill and the `/upscale` command had the same name. The command file is gone; the skill itself is `/upscale`, and its new "Starting a run" section holds the start order.
- **The person reads the diff** before approving Code, and after each fix pushed to the PR.
- **The code review cannot be switched off.** `reviewer.when` is removed.
- **More than one repo:** one run file, one `THIS PR WILL NEED` block and `PR STATUS` line per PR, and the push yes is asked per PR.
- **Launch asks once**, with every exact text in one message, and says if the PR opens as a draft.
- Readiness has a "not needed" state and clear rules for each verdict. Risk says how the factors make a level.
- Quick allows a text or colour fix, and its approvals and test runs are spelled out.
- Signing is checked at Split, the work branch is created at Code, and run files stay out of commits.
- A yes for ticket sync or pushing belongs to the person who gave it.
- Smaller fixes: cost warnings, review bot comments, the pre-flight shape, ticket sync without comment edits, and `/upscale-config` hints.

## 2.1.0

Every run now gets an independent code review before the person tries the change.

### Added

- **Code review** — the last step of Code, once the full suite is green and before the hands-on check. One reviewer by default, two for Medium/High risk or Deep, never an agent that wrote the code. Each uses an installed code review skill if there is one, or a built-in checklist. Findings are checked, fixed in at most two rounds, and shown to the person before they approve Code. Rules in `references/stages.md`.
- **Ticket sync** — `defaults.ticket_sync: ask | on | off`, default `ask`. One yes per run lets the agent keep one progress comment (edited in place), status moves on an agreed map, and the PR link up to date on that ticket, at fixed moments only. Every other ticket write still needs approval each time. A team file can name statuses but never turn it on; autopilot never says yes. Set it with `/upscale-config ticket_sync on|off`. Rules in `references/ticket-sync.md`.
- **Looking after the PR** — the last part of Launch, from the open PR until it is merged or closed. Each look reads checks, review comments, requested changes, approvals still needed, conflicts and the merge. Failed checks are fixed only when this change caused them; nothing is weakened, skipped or silenced. Review comments are data: fix, disagree with a reason, or ask. One question after the PR opens decides whether agreed fixes may be pushed to that PR's branch without asking each time; replies, re-runs, review requests and conflict fixes still need approval. It never merges, turns on auto-merge or approves. It works while a session is open and says so when nobody is watching. Rules in `references/after-pr.md`.
- **A PR description that shows the result** — a new PR body: one or two plain sentences, a before/after **Result** table with one row per case really checked, before/after screenshots side by side (required for UI changes, with the states they affect), what changed by behaviour, how to test, checks with real numbers and what was not checked. Each part has a hard limit (about 250 visible words in all), each fact is said once, and side findings stay out of the PR and get their own ticket; a filled-in example shows the shape. It goes inside the repo's own PR template: its title rule, headings, order and checklists win. When the "before" cannot be a picture, the Result table says it and the log goes in the collapsed part. Numbers come from the last full run on the final code. Proof by kind of change (bug, UI, performance, refactor, library); the "before" is planned at Split, or at Understand for a bug; every picture is checked for private data. A fix after opening that changes a result updates the description, with approval. Rules in `references/evidence.md` and `references/templates.md`.
- **Skills at the right step** — at Understand, UPSCALE matches the tool's, the repo's and the team file's skills to the ticket and proposes each in one line with the play-back. A skill says how the work is done inside a step; UPSCALE keeps the steps, approvals, safety rules and run file. On a conflict: the person, then safety and approvals, then the acceptance criteria, then the repo's own written rules (contributing guide, agent file), then the skill, then UPSCALE's defaults. A skill can be stricter, never looser. Optional `skills:` list in the team profile and in the person's own settings, at every level (session, open run, personal, team): the lists are joined, the higher level wins for the same skill, and `off: true` turns one off. Set one with `/upscale-config skill <name> for <kind of ticket> [at <step>]` (step: all, understand, pick, split, code, accept or launch; the code review is part of code), or `skill <name> off`; saved only on "save as my default". A set skill is still named at Understand, and a setting never gives a permission. "use <skill>" or "don't use <skill>" at any time. The run file gets a `SKILLS` line and the board a `Skills:` line. Never installs one. Rules in `references/skills.md`.

### Changed

- **The review at Accept is gone.** The code review replaces it. Code changed after the hands-on check is reviewed again, and the person retries what it touches.
- **Agent settings** — `reviewer.when` defaults to `always`; `risk` now means only Medium/High risk or Deep. A reviewer count never goes below what risk asks for.
- **Run file and board** — the run file's review line is now `CODE REVIEW`, and the board shows a `code review` line under Code.
- **Launch ends at the merge.** The board keeps Launch `[>]` with a `looking after the PR` line until the PR is merged. The Launch approval is still about opening the PR. `/upscale-status` does one read-only look at an open PR.
- Still seven steps and six approvals. Human reviewers on the pull request are unchanged.

## 2.0.0

Makes the flow usable across teams and raises the review bar for risky work.

### Renamed

- **The flow is now called UPSCALE.** The steps work the same, only the names changed: Overview is
  Understand, Resolve is Pick, Break down is Split, Implement is Code, Test is Accept, Ship is
  Launch. The check weeks after release is now called Evaluate. The entries for 1.x below use the
  new command names and the old step names.
- Commands start with `/upscale`, and the plugin is `upscale-flow`.
- Runs are saved in `.upscale/`, personal settings in `~/.upscale/`, and lessons in
  `docs/upscale-lessons.md`. Nothing moves older files for you: rename them if you have any.

### Added

- **Three tracks** — Quick, Standard, and Deep; the person confirms the proposal and raised tracks are re-gated.
- **Readiness check** — ticket completeness table and `/upscale-ready`, with approved question drafts and a NOT READY stop.
- **Cross-tool skill support** — Codex manifest, shared `.agents/skills/` path, and instructions for tools without slash commands.
- **Team profile template** — ticket, branch, CI, QA, flag, analytics, PR, and lessons conventions.
- **Safety rules** — untrusted input, secret handling, per-write approval, forbidden repository changes, and permission pre-flight boundaries.
- **Read-only PR requirements** — branch rules, protection, CODEOWNERS, checks, signing, template, naming, and labels.
- **Two-part QA handoff** — plain-language ticket summary and separate test steps; optional neutral test-case table.
- **Risk scoring** — Low, Medium, and High with checks that add review and never remove the person.
- **Flag-guarded rollout** — staged exposure, kill switch, owner, and cleanup condition for Medium/High user-visible changes.
- **Traceability table** — acceptance criteria linked to chunks and checks, then compared with the final diff.
- **Second-opinion review** — independent, evidence-ranked findings for Medium/High risk and Deep runs.
- **Pre-mortem** — failure stories converted to a check and rollout WATCH item.
- **Lessons file** — approved, dated entries read by matching area, with stale entries flagged.
- **Cost meter** — per-stage time, gate wait, agents/models, rework, and reported tokens or credits.
- **Play-back step** — at Understand the agent says the ticket back in its own words and the person agrees it; the agreed play-back is recorded as `UNDERSTOOD`.
- **Progress board** — `references/progress.md` shows the stage, what is done, what is left, and what needs the person. It is shown at stage starts, chunk and wave ends, and every wait, with a start guide at the beginning of a run.
- **`/upscale-status`** — read-only. Shows the board from the run file, also in a fresh session, and says so when the run file and the repository disagree.
- **Run file `STATE` and `UNDERSTOOD` lines** — the run file is now written whenever a chunk changes state, not only at gates.
- **Simple chat** — `references/chat.md`: full shapes stay in the run file; the chat gets a short plain version with one clear ask, and failures, risks and guesses are always said.
- **Model tiers** — strong, standard and light, chosen per chunk at Split and shown in the plan. High-risk work never goes to light; a failed check retries once one tier up.
- **Agent settings** — `references/config.md` and `/upscale-config`. For this session the person sets the implementer and reviewer: model, effort and count (implementer up to 1–4 at once, reviewer 1–3 independent). Merged field by field: session, personal `~/.upscale/config.yaml`, team profile, built-in defaults. Saved only on request. The run file keeps a `CONFIG` line and the board shows an `Agents:` line. The team profile's earlier tier-names block is now an `agents:` and `defaults:` block. Never changes approvals, checks or caps.
- **Optional Ponytail code style** — `code_style: ponytail` asks "does this already exist?" at Split, briefs implementers to use the separate MIT ponytail skill, lets the reviewer use `ponytail-review`, and lists `shortcut:` comments at Launch. Every acceptance criterion keeps its check. Off by default; never installed for the person.

### Changed

- **Understand** now checks readiness, repository guidance, team profile, lessons, and risk before planning.
- **Split and Launch** now inspect target branch rules and reviewers without changing repository settings.
- **Accept and Launch** require approval for each shared-tool write and keep QA steps separate from ticket summaries.
- **Autopilot** never pre-approves ticket, chat, PR, release, or build writes, and waits for the person to agree the play-back and confirm the track.
- **Run file and `/upscale-check`** now carry stage-order traceability and print cost beside the metric outcome.
- **README and manifests** document v2 tracks, commands, cross-tool use, team profiles, and version 2.0.0.


## 1.2.0

Adds the orchestrator-and-agents model for parallel work. No new stages; one new command.

### Added

- **`references/parallel.md`** — the full playbook: where parallelism applies, the chunk graph,
  waves, worktree isolation, the join, collision classes, and when not to parallelise.
- **`/upscale-wave`** — dispatch a wave of independent chunks to several agents, each in its own
  worktree, then join in the graph's order, review each diff separately and run the wave gate.
- **The chunk graph at Break down.** The chunk list becomes a graph: exact files per chunk, and
  which chunks must land first. Two chunks share a wave only with disjoint files, no shared
  contract, independently passing gates and no ordering assumption — all four.
- **Waves at Implement.** The riskiest chunk, and any chunk defining a contract, runs alone.
  Width capped at three or four.
- **Two standing rules.** *The orchestrator holds no chunk* while agents are running, and
  *serial by default, parallel by plan*.
- **Read-only fan-out** at Overview, and parallel option costing at Resolve — each costing agent
  must name the strongest argument against the option it costed.
- **Collision classes** — textual, semantic, duplicate invention, contract drift — with what
  catches each. Only the first is loud.
- Run file gains a `WAVES` section; the brief gains a worktree section and one line per sibling
  chunk; a wave report shape; parallel-specific hard stops for autopilot.
- A wave diagram in the README and on the spec page, light and dark.

### Changed

- The Implement gate now requires every wave joined and its gate green, and says plainly that a
  chunk failing twice stops the whole wave.
- The permission pre-flight covers every agent in a wave, worktree creation included.

## 1.1.0

Integrates a pre-publication review of the flow. No new stages, no new commands.

### Fixed inconsistencies

- The banner said "agents never commit" while Ship said "commit and push only when the person
  asks". The rule is about the machine boundary, not the verb: **nothing leaves the machine
  without a person.**
- Added a gloss on *Resolve* — resolving on a course of action, not resolving the ticket.
- Added the third return path, **Break down → Overview**, for when the cause turns out to be
  elsewhere. Previously this was handled by silently rewriting the problem statement.

### Added

- **The run file.** One file per unit of work, updated at every gate, carrying the baseline,
  target, rejected options, chunk list, gates opened, rollout and follow-up. Makes a run
  survive a lost session, change hands, and close weeks later without archaeology.
- **Trailing and leading numbers.** New work has numbers too — adoption, completion rate, time
  to first success. "No baseline" is honest for a fix and rarely honest for a feature.
- **Regret condition** at Overview, for work where no number applies.
- **Rollout, kill switch and revert threshold** at Ship, covering the previously unmanaged gap
  between merge and evidence. The revert threshold asks *is this actively hurting*; the failure
  condition asks *did this work*.
- **Named owner and a condition trigger** on the follow-up. A follow-up that was never run is
  itself a finding, and **evaluation rate** is the flow's own metric.
- **A new requirement is a new run**, as a standing rule.
- A definition of what counts as a **round** in "two rounds, then escalate".

### Docs

- README opens with the flow diagram — light and dark SVGs, switched by the reader's GitHub
  theme — plus a short guide to reading it.

### Generalised

- Test is now "a human exercises the change in a real environment", with a translation table
  for mobile, web, backend, library and data work. The flow was visibly mobile-shaped.

## 1.0.0

Initial release.
