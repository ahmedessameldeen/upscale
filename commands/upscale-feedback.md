---
name: upscale-feedback
description: Draft short feedback on UPSCALE itself and, after your yes, file it as a GitHub issue in UPSCALE's own repo. About the workflow, not your code.
argument-hint: "[what should be better]"
---

# /upscale-feedback

Feedback on UPSCALE: $ARGUMENTS

Load the `upscale` skill and read `references/feedback.md` and `references/chat.md`. This command
does not start a run or move one forward. It works also when `defaults.feedback` is `off`.

1. **With text:** draft the issue from it.
2. **Without text:** use the open run's `FEEDBACK` notes. None: ask one question, what should be
   better.
3. Follow `feedback.md` for what to leave out, the draft and sending. Nothing is sent without the
   person's yes.
