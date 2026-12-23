# Show the change

A pull request that fixes or improves something must show the result. A reviewer who can see
the change reviews it better than one reading a description of it. The PR description's shape
is in `templates.md` (PR body). This file says what proof goes in it and how to get it.

## Plan the "before" first

The "before" is hard to get once the code has changed. Plan it before any code changes: at
Split, or at Understand for a bug, while it can still be reproduced. Write the plan in the run
file's `EVIDENCE` line: which cases, which proof, which states. Capture the "before" on the
unchanged build.

## Proof by kind of change

| Kind of change | Proof |
|---|---|
| Crash or bug | The steps. Before: the failure (a screenshot if it shows, else see below). After: the same steps working. |
| UI | Before and after screenshots of each affected state. A recording for a flow or motion. |
| Performance | Same device, same steps, the number of runs, and the median, before and after. |
| Refactor | Behaviour unchanged: the same tests pass before and after, with their counts. |
| Library or API | A short sample use and its real output. |

Never use a number or picture that was not really measured or taken. Mark an estimate as an
estimate. A case that was not checked is said under Checks, never left out quietly.

Numbers come from the last full run on the final code. Earlier counts in the run file are out of
date, not a disagreement: use the latest. When two records of the same run disagree, check again.
If you cannot check, leave that detail out and tell the person.

## When the "before" is not a picture

A crash or a silent failure has no honest "before" picture. Say the failure in the Result
table, put the log in the collapsed part, and show the "after" pictures side by side. Never use
a picture that looks normal as a "before".

## What to capture

| Source | Good for |
|---|---|
| Device screenshot | The real thing — real data, real fonts, real density |
| Screen recording | Flows, animation, timing, gestures |
| Component previews | Many states at once, cheaply, with no device |
| Design frame beside the build | Proving the implementation matches the spec |
| A chart of the metric | Fixes where "before" is a number, not a picture |

## Screenshots in the PR

- Before and after side by side, the same size (about 250 px wide), each with a caption
  (limit in `templates.md`, PR body).
- UI change: required, for each state it affects: dark mode, right-to-left, small screen, when
  relevant.
- Flow or motion: a recording.
- No visible change: leave the Screenshots part out. The Result and Checks tables carry the
  proof, and a log goes in the collapsed part.

## Rules

1. **Capture the "after" during Accept**, while the build is on a device and the state is
   already set up. Reconstructing it later costs far more.
2. **Before and after, side by side**, beats after-only. For a fix, the "before" is the whole
   argument. When it cannot be a picture, see above.
3. **Check every picture and recording for private data** before it leaves the machine: names,
   phone numbers, balances, addresses, tokens. Crop or blur it. Use test accounts where you can.
   If it cannot be cleaned, do not use it, and say so.
4. **Images get into the PR one of two ways.** If the agent has a browser and the person
   approved the PR text and pictures, it may upload them through the PR's web page. Otherwise,
   most platform CLIs cannot upload images, so capture the files, name them clearly, and hand
   over the block below. Do not pretend an upload happened, and do not commit screenshots into
   the source tree to work around it.

## The handover block

When the agent cannot upload, produce this and say plainly that the person has to paste it:

```markdown
| Before | After |
|---|---|
| <img src="PASTE_URL_1" width="250"> | <img src="PASTE_URL_2" width="250"> |
| <caption> | <caption> |
```

with the local file paths listed underneath, named so the order is obvious:

```
01-before-checkout-crash.png
02-after-checkout-crash.png
```

## UI comparison

Compare against the design frame and its **tokens** — the numbers, not the vibe. Spacing,
type scale, colour token names, corner radii, state colours. "Looks right" is not a
comparison.

Add previews for the states this change affects. Thin preview coverage is normal; adding them
for the affected states is usually a real improvement rather than noise.
