---
name: upscale-check
description: Evaluate — re-run the baseline query weeks after a fix shipped and find out whether the number actually moved. The step almost every team skips.
argument-hint: "<the follow-up ticket, PR, or the baseline metric>"
---

# /upscale-check

Evaluate: $ARGUMENTS

**A merged pull request is a claim, not evidence.** The evidence arrives weeks later, in the
data.

## How to run it

Load the `upscale` skill and read `references/metrics.md`.

1. **Find the baseline.** Read the run file — metric, exact query, value, date, version were
   recorded at Understand. No run file: the follow-up ticket carries the same query, so use it.
   If neither has a recorded query, say so plainly: this check cannot be completed, and that is
   a finding about the process, not about the fix.
2. **Check the timing first.** Has the release reached real adoption? Most crash tools report
   version adoption — use that as the trigger rather than a guessed date. Comparing too early
   produces a confident wrong answer. If it is too early, say when to come back.
3. **Re-run the identical query.** Not a similar one. Not a better one.
4. **Check the failure condition too** — the "what would say it did *not* work" agreed at
   Pick. This is what catches a fix that moved its own metric by pushing the cost somewhere
   else.

## Report the outcome

| Outcome | What happens |
|---|---|
| Moved as expected | Close it, and say so on the original ticket. This is how a team learns which fixes actually work. |
| Did not move | Reopen at **Understand** — now with better data than the first time. |
| Moved, something else worse | New problem, new pass. Better found by you than by a user. |

## Output shape

Write this into the run file. In chat, say the outcome first in plain words — did the number
move? — then the cost and the next step (`references/chat.md`).

```
BASELINE    metric / query / value / date / version
NOW         the same query, re-run · value / date / version
ADOPTION    what share of users are on the release
TARGET      agreed at Pick · met | not met
NEGATIVE    the failure condition · triggered | clear
OUTCOME     moved | did not move | moved, something else worse
COST        track · risk · stage time · gate wait · agents/models · rework · tokens/credits
NEXT        close it · reopen at Understand · new pass
```

Record COST beside OUTCOME in the run file. Use “not reported” when token or credit data is unavailable; never estimate.

Whatever the result, write it back onto the original ticket and into the run file, and set
`STATE` to `Evaluate · done`. An unrecorded outcome teaches nobody anything. With ticket sync on
for this run, the result goes in the progress comment (`references/ticket-sync.md`). Any other
ticket write, closing a ticket included, needs approval of the exact text (`references/safety.md`).

If the outcome qualifies under `references/lessons.md`, draft a lesson entry.

**If the check was never run until now**, say that too. A follow-up that sat unopened past its
trigger is itself a finding — the flow quietly dropped its own Evaluate step while everyone
involved believed the number had been checked.
