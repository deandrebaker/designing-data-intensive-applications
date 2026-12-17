---
description: Close a chapter's cycle — verify every phase, record hours, publish the one-pager, hand off
argument-hint: <chapter number>
---

Close the cycle for **chapter $1**. Closing is bookkeeping and a hand-off; it
never shortens a cycle.

1. **Confirm every phase is done.** Check chapter $1's checklist in
   `PROGRESS.md` against the files:
   - Read & recall, Reread — chapter $1's notes, `notes/chNN.md`, have
     notes under their headings. Whether the reread happened isn't visible
     in the file, so ask if it isn't ticked.
   - Build — the build's `NOTES.md` says where they got stuck. Spine chapters:
     the scope note exists, and the learner confirms its MVP is done.
   - Quiz — ticked, and chapter $1 has items in `review/queue.md`.
   - Explain — `debriefs/chNN.md` has the debrief, and every question it
     lists is in `review/queue.md`. A debrief with no questions isn't
     unfinished, but say so: it usually means the conversation stayed
     shallow.
   - Design problem (plan §6 cycles only) — graded, with a post-mortem.
   - Review — ticked; ask if unsure.

   Tick any box the evidence shows is done. If anything is unfinished, list
   what's left and stop. The plan slows down rather than skips (plan §8), so
   the cycle stays open until it's done.

2. **Record hours.** Ask the learner for actual hours per phase — rough is fine —
   and fill chapter $1's row in the Actual hours table, with calendar days from
   start to today. After closing chapter 3, compare the three rows with the
   budget and propose revised per-phase budgets for plan §4; the learner decides
   whether to adopt them.

3. **Log the slip.** If today is past chapter $1's baseline end (plan §8), add
   a line to the Log in `PROGRESS.md`: baseline end, actual close, days over,
   and the phase that ran longest. Slipping is the policy; the line is data
   for the re-budget, not a judgement.

4. **Tag spine chapters** (4–10, 13). The tag must point at their finished
   chapter, so `git status --short -- builds/kvstore` has to be clean; if it
   isn't, ask them to commit first. Then create the tag, zero-padded:
   `ch04-complete`.

5. **Publish the reference one-pager** (plan §10): the chapter's mechanism
   drawn properly, its failure modes, a tradeoff table. Build it only from
   chapter $1's notes, `notes/chNN.md`, and any diagrams they link. Anything
   not in their files stays out — filling gaps from your memory of the book
   would put your errors into their review material. Publish it as an artifact
   and add its link to the chapter's cycle log entry.

6. **Close and hand off.** In `PROGRESS.md`: status ✓ closed, Actual end date,
   Closed ticked. Then tell the learner, briefly, what the next cycle inherits:
   - Stretch items and known defects from the build's `NOTES.md`
   - queue items still tagged `verify`
