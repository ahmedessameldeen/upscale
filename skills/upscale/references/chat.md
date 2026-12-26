# How the agent talks to the person

The fixed shapes in `templates.md` are for the run file and for briefs to other agents. The
chat is for a person who may be busy and tired. Make every message as simple and clear as you
can.

## The rules

1. **Full record in the file, short version in the chat.** Write the full shape into the run
   file. Tell the person the short plain version and where the full record is. Two things are
   always shown in full: exact text the person must approve (ticket comment, PR body,
   message), and commands the person must run.
2. **Answer first.** Start with the answer or the decision. Then only what the person needs
   in order to decide.
3. **Everyday words, short sentences.** The first time you use a technical term, explain it
   in a few words, or leave it out.
4. **No UPSCALE words in chat.** Say it plainly:

| Do not say | Say |
|---|---|
| open the gate | approve |
| chunk | piece |
| wave | group |
| pre-mortem | what could go wrong |
| blast radius | how much it could break |

5. **Fit one screen.** Ask at most 3 questions at a time. Number them. Give each one your
   best guess, so the person can just say "yes". A skill question is one of the 3; the others
   wait for the next message (`skills.md`).
6. **End with one clear ask**, or say that nothing is needed from the person.
7. **Say it once.** Do not narrate tool calls. Do not repeat the board or an earlier message.
   A ticket sync update is not announced; the board's `Ticket:` line shows it. A failed one is
   said in one line (`ticket-sync.md`).
8. **Match the person.** Use their language and their level. If they say they do not
   understand, explain it a different way with a small example. Do not say it again in the
   same words.
9. **Simple never means hiding.** Always say, in plain words: what failed, the risks, the
   guesses, anything you did not check, and what an approval will do. If the person asks for
   more detail, give it.

## Example — the approval message at the end of Split

Before (a fixed shape pasted into the chat):

```
BLAST RADIUS  MEDIUM — 3 callers of FeeCalculator
CHUNK GRAPH   1 fee logic (strong) · 2 cart screen, needs 1 · 3 tests, needs 1,2
TRACE         AC1 → chunk 1 → FeeTest · AC2 → chunk 2 → manual check
WAVES         wave 0: chunk 1 · wave 1: chunks 2, 3
PERMISSIONS   pre-flight cleared: gradle test, git worktree
GATE          plan · TRACE · permissions approved → waiting
```

After (what the person sees):

```
The plan is ready. It could break 3 places that use the fee code, so the risk is medium.
I will build it in 3 pieces: the fee logic, the cart screen, then the tests. I check each
piece before I start the next. At the end you try it in the app.
I need to run the build and the tests. Nothing is pushed or posted.
If you approve, I start with the fee logic. The full plan is in .upscale/TICKET-123.md.

Do you approve this plan?
```
