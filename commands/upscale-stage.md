---
name: upscale-stage
description: Enter the UPSCALE flow at a named stage — understand, pick, split, code, accept or launch — for work already in progress.
argument-hint: "understand | pick | split | code | accept | launch [quick|standard|deep]"
---

# /upscale-stage

Enter the flow at: $ARGUMENTS

If a track is supplied, propose it with a one-line reason and get confirmation. Otherwise read the run file or propose a track before continuing. Risk may require a higher track; never lower it silently.

If no stage was named, say which stage the work appears to be at, and why, then ask the
person to confirm before proceeding.

For Evaluate, use `/upscale-check`.

## How to run it

1. Load the `upscale` skill and read **only** that stage's section in `references/stages.md`.
2. **Look for the run file first.** If this work has one, read it — the baseline, target,
   rejected options and chunk list are already recorded and do not need re-deriving. If it does
   not exist, open one now with whatever is known, and say which fields are missing. Load its
   agreed skill again, and look for others that fit this stage. A new one needs the person's yes
   before you use it (`references/skills.md`).
3. Confirm in one line what the previous gate established. If the previous gate was never
   opened, say so — entering mid-flow without it is how a run ends up with no baseline and
   no target.
4. Do the stage. Write its output into the run file in the fixed shape from
   `references/templates.md`; tell the person the short plain version (`references/chat.md`).
5. State the gate and stop. When it opens, write the result into the run file.

## Entering without the earlier gates

Two things are load-bearing and are worth reconstructing before continuing:

- **The baseline number** (Understand). Without it Evaluate cannot happen, because there is
  nothing to re-run later.
- **The target metric and its failure condition** (Pick). Without it "did it work?" has no
  answer.

If either is missing, get it now rather than carrying on without it. It costs a few messages
here and a whole release cycle later.
