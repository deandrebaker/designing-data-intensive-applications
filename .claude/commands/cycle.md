---
description: Start a chapter's cycle — scaffold its files, set the build goal and timebox
argument-hint: <chapter number>
---

Start the cycle for **chapter $1** of DDIA.

1. Check that the previous chapter is closed: its status in `PROGRESS.md` is
   ✓ closed. If it isn't, say so, point them at `/close` for that chapter, and
   stop. Scaffold anyway only if the learner explicitly says to. (Chapter 1 has no
   previous chapter.)

2. Read `plan/2026-09-13-ddia-learning-plan.md` — specifically the build spine
   table, scope notes and open questions (§5), and whether chapter $1 is a
   design-problem cycle (§6).

3. Create `explainers/chNN.md` if it doesn't exist: the heading
   `# <chapter title>, explained`, then a comment holding the audience (a
   competent engineer who hasn't read DDIA), the constraint (no jargon
   undefined in the same document) and the Feynman steps: write it from what
   you understand first; where it stalls or reaches for jargon, that's a gap,
   so go back to the book or the notes, then rewrite it simpler. For chapters
   1–3, add that Connections is scored against systems they've built (rubric
   dimension 5). No other content.

   Leave `notes/ddia.md` alone. The learner copies chapter $1's headings in
   from the book as they read. You don't know the 2nd edition's headings, so
   any heading you wrote would be a guess.

   The build lives under `builds/`, which is the learner's; your edit tools are
   denied there. Tell them what to create instead: the build directory named
   in the spine table, with a `NOTES.md` for recording where they got stuck.
   For spine chapters, that's a new `## Ch $1` section in
   `builds/kvstore/NOTES.md`, opening with the scope note — MVP / Stretch /
   Ignored (plan §5) — written before any code.

4. Update `PROGRESS.md`: mark chapter $1 in progress, fill in its Actual start
   date (today), update the Current cycle line, and copy the phase checklist
   into the cycle log under a heading for this chapter. On cycles without a
   design problem, write that line as plain text, not a box; on non-spine
   chapters, note "no tag" on the Closed line.

5. Then tell them, briefly:
   - the chapter's title
   - the rhythm for phase 1: read one section, shut the book, write its notes
     in `notes/ddia.md` under its heading copied exactly; the reread at the
     end of the chapter is where they get fixed
   - the build goal in one or two sentences, and its 3.0h timebox — a
     checkpoint, not a cutoff (plan §4)
   - for spine chapters: write the scope note before any code
   - whether a design problem lands this cycle, and which one
   - which items are due in `review/queue.md` this cycle
   - any open question from plan §5 that's raised at this chapter or due
     before this chapter's build — quoted verbatim, with no hint toward an
     answer

Do **not** summarize the chapter, preview its concepts, or explain what they're
about to read. The first read should be unspoiled.
