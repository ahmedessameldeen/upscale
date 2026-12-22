---
name: upscale-ready
description: Check whether a ticket has enough information to begin UPSCALE. Runs readiness only.
argument-hint: "<ticket URL or id>"
---

# /upscale-ready

Run the UPSCALE readiness check on: $ARGUMENTS

Load the `upscale` skill and read `references/readiness.md` and `references/safety.md`.
Return the verdict first in plain words (`references/chat.md`), then only the required
readiness table and numbered questions if needed. Draft questions for the ticket author; post
them only after the person approves the exact text. A NOT READY verdict stops this command. Do not plan or enter another stage.
