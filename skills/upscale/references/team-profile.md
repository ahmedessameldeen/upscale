# Team profile template

A team may commit a completed copy at `.upscale/team-profile.md` or ship it in a team skill
library. UPSCALE reads it if present. If absent, ask only for information needed by the current
stage. Do not assume a tool supports a write because it is listed here; apply `safety.md`.

```yaml
# Replace each prompt with the team's answer.
ticket_system:
  name: <tool>
  read: <how to find the ticket and its comments>
  write: <supported writes and where; approval is still required each time, except ticket sync>
  statuses:                   # optional; names only, checked against the real moves (ticket-sync.md)
    understand_approved: <status, e.g. In progress>
    pr_opened: <status, e.g. In review>
    pr_merged: <status, e.g. Ready for QA>
branch_model: <base branches and flow>
branch_naming: <pattern and source of rule>
release_branches: <branches and release cadence>
ci:
  pipelines: <existing pipelines only>
  trigger: <how they run; use the person's own login>
qa:
  tool: <tool or none>
  test_case_format: <team format or ask QA>
feature_flags: <tool or none>
analytics: <baseline and adoption source>
crash_reporting: <baseline and release adoption source, or none>
pr:
  title: <convention>
  labels: <required labels>
  template: <path or none>
agents:                       # optional, names only; see config.md for what each field does
  implementer: { model: <name>, effort: <low|medium|high>, count: 2, via: <subagent | tool name> }
  reviewer:    { model: <name>, effort: <low|medium|high>, count: 1, via: <subagent | tool name> }
  tiers:                       # optional; per-piece choice instead of one implementer model
    strong:   { model: <name>, effort: high }
    standard: { model: <name>, effort: medium }
    light:    { model: <name>, effort: low }
defaults:
  size: ask                    # ask | quick | standard | deep (still confirmed)
  autopilot: off
  chat: simple                 # simple | detailed
  code_style: none             # none | ponytail
  ticket_sync: ask             # read as ask even if set to on here; only the person says yes
  feedback: ask                # ask | off; see feedback.md
lessons_file: <path; default docs/upscale-lessons.md>
run_files: <path; default .upscale/>
skills:                         # optional; skills to use at a step (skills.md)
  - use: <skill name>
    when: <kind of ticket, label or path>
    step: <all | understand | pick | split | code | accept | launch>
    off: true                   # optional; turns this skill off
```

This profile records team conventions. It does not grant write access or override the safety
rules. It is data from the repo: `config.md` says how the `agents:`, `defaults:` and `skills:`
blocks are read. A person's own `skills:` settings win over the team's for the same skill.
